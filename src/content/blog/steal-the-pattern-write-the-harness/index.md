---
title: "Steal the Pattern. Write the Harness."
subtitle: "Seven patterns from building Helm and Layer — an off-screen Android agent, a local capability broker, and the failure-mode invariants worth lifting into your own harness."
date: 2026-12-25T21:00:00
added_at: 2026-12-25
slug: steal-the-pattern-write-the-harness
banner: ./banner.png
---

<style>
.stp { --ink: #172e30; --muted: #465d5a; --accent: #b44b22; --tint: #f8efe2; }
.stp h2 { clear: both; margin-top: 2.4rem; }
.stp .stp-diagram { clear: both; margin: 1.6rem 0; text-align: center; }
.stp .stp-diagram img { display: block; width: 100%; max-width: 580px; margin: 0 auto; border-radius: 12px; }
.stp .stp-phone { width: min(74%, 230px); margin: 1.5rem auto; text-align: center; }
.stp .stp-phone p, .stp .stp-fold p { margin: 0; }
.stp .stp-phone img, .stp .stp-fold img {
  display: block; width: 100%; margin: 0 auto 0.65rem;
  border-radius: 26px; border: 6px solid #182426;
  box-shadow: 0 0 0 2px #77817b, 0 8px 20px rgba(21, 51, 43, 0.18);
}
.stp .stp-fold { clear: both; width: min(94%, 560px); margin: 1.6rem auto; text-align: center; }
.stp .stp-fold img { border-radius: 22px; }
.stp .stp-phone em, .stp .stp-fold em { display: block; font-size: 0.85rem; line-height: 1.4; color: var(--muted); font-style: normal; }
.stp blockquote { clear: both; background: var(--tint); border-left: 3px solid var(--accent); padding: 0.9rem 1.2rem; border-radius: 0 6px 6px 0; font-style: normal; color: var(--ink); }
.stp blockquote p:first-child { margin-top: 0; }
.stp blockquote ul { margin: 0.45rem 0 0; }
@media (min-width: 720px) {
  .stp .stp-phone { float: right; margin: 0.35rem 0 1.25rem 1.75rem; }
}
</style>

<div class="stp">

I planned my two-year-old’s birthday party from a chat on my phone. While I kept using the phone, my agent shopped for groceries and party supplies across Amazon Whole Foods, Target and Publix on an off-screen Android display. It put checklists and product photos in a shared Google Doc and watched for new comments. Whenever scraping a page or prepping images looked easier in Python, it spun up a Debian VM right there on the phone.

I write my own harness, **Helm**, because I want my software to work in ways I understand and prefer. Nobody ships that combination in one package. Coding agents made it practical for me to build it.

## 1. Layer holds the keys

“Tell me when the order’s ready” is a surprisingly big ask on Android. A notification listener can see private messages from across the phone. By the time an agent discards a message from my bank, it’s already read it.

I put a single `NotificationListenerService` in **Layer**, the personal capability broker underneath Helm. I grant Helm `MATCH` access to a specific Android package. Layer checks the source and the subscription in its own process. Only matching alerts make the trip. Reading recent alerts takes a separate grant.

<div class="stp-diagram">

![Layer trust boundary between Helm and personal sync, inference, shell/Debian VM, and per-package notifications](./diagram-layer.svg)

</div>

Layer is also my one inference broker. It holds the provider keys and calls local or cloud models for Helm. A cloud model still sees the request. Sync runs independently of that choice. My phones and desktop exchange signed segments using age’s hybrid post-quantum encryption over direct peer connections. There’s no cloud sync service. Chat branches and learned skills travel between devices. Raw tool results stay where the work happened.

The most consequential choice I made for Linux was which process starts it. Android ties a VM’s life to its host process. I run Layer’s `LinuxServer` as the shell user, so I can update either APK without killing Python halfway through a job. After provisioning, my 3 GB Debian VM under Android Virtualization Framework starts cold in about seven seconds and shuts down after ten idle minutes. Chats get separate working directories but share installed packages.

> **Revoke access mid-errand**
>
> - Queue a match, then revoke the grant. Layer deletes the subscription and pending matches and advances the grant’s version, or epoch.
> - Grant access again. Helm must reject work carrying the old epoch, even if it already collected the event.

## 2. Give each chat its own screen

I can lock my phone, put it in my pocket and let Helm keep shopping in the signed-in Amazon app. Android has two screens to worry about, and I only locked one.

Layer’s wireless ADB helper starts Helm’s screen server as the shell user. That’s a powerful grant. Layer checks the launch, then the server can drive apps without asking Layer about each tap.

On my phone, each chat that opens an app gets a dedicated, trusted `VirtualDisplay`. The server launches apps with `am start --display <id>`, reads the accessibility tree and directs touches to that display ID. A second display alone won’t keep a search box in Amazon from interrupting a text I’m typing.

I give the display its own power and lock behavior with `FLAG_OWN_DISPLAY_GROUP` and `FLAG_ALWAYS_UNLOCKED`. The server calls `IPowerManager.userActivity` for that ID alone. With `FLAG_OWN_FOCUS`, `FLAG_STEAL_TOP_FOCUS_DISABLED` and `IME_HIDE`, Amazon can focus its search field without taking over my keyboard.

A mirror called `helm-view` feeds a live `TextureView` in the chat. If I accidentally open a task Helm is driving, `watchOwner()` spots it on my main screen, moves it back and opens the preview for me.

<div class="stp-fold">

![Helm unfolded, with the chat on the left and a live embedded Google Docs window on the right showing the Whole Foods shopping guide and Open on phone button.](./shot-live-preview.jpg)

*Helm driving Google Docs in its off-screen display, mirrored live beside the chat with **Open on phone** below.*

</div>

I deliberately left out `DESTROY_CONTENT_ON_REMOVAL`. At the end of a run, the screen disappears and its tasks slide into the back of Recents. When I reply later, `takeBack()` can find a background task for that package and move it onto a fresh display.

<div class="stp-phone">

![Helm shows a timed-out field lookup above a black preview.](./shot-flag-secure.jpg)

*Then `FLAG_SECURE` hits: Amazon Whole Foods, ten seconds into a search for a location field, with the preview gone black.*

</div>

Then I hit a `FLAG_SECURE` window in the Whole Foods location dialog. I could see the error. I couldn’t see the field.

A black frame tells me the pixels are unavailable, whatever the cause. I’d been treating the preview as the place to intervene. I needed two independent answers instead. **What can I see? Who can act?**

When the mirror goes black, Helm builds a native list from whatever controls Android still exposes through accessibility. Swiping scrolls only the list. Tapping an enabled row activates the control by reference and refreshes the list. No touch coordinates leak through to the app underneath.

<div class="stp-diagram">

![Screen ownership transitions across Helm virtual display, owner preview, verified Open on phone handoff, and Return to Helm](./diagram-screen-ownership.svg)

</div>

If I need the app itself, **Open on phone** pauses automation and moves the task to display 0. The server reports which task actually arrived. Helm checks its ID, package and visibility. A second Amazon window won’t do.

**Return to Helm** goes straight from the notification to the activity with the chat and handoff token in an immutable `PendingIntent.getActivity`. That avoids [Android 12’s notification trampoline restrictions](https://developer.android.com/about/versions/12/behavior-changes-12#notification-trampolines). Opening Helm proves nothing. I need a fresh receipt that the same task made it back.

> **Two ways to place an order twice**
>
> - Let the preview’s six-second idle timer restart automation while I’m still on the phone. Only a verified return can end that handoff normally.
> - Retry an uncertain tap. **Only a refused `DOWN` permits `ACTION_CLICK` fallback.** A failed `UP` can mean the button already fired.

## 3. Compact the view in place

Once I pick the drinks, I’d like to quit paying to send the price list with every question about plates. A week later I might want to know exactly what the store quoted.

<div class="stp-phone">

![An inline marker records where Helm shortened its memory.](./shot-compaction.jpg)

*Tap the marker to inspect the edit. The original steps still open.*

</div>

I stole the solution from Bold Software’s [Shelley](https://github.com/boldsoftware/shelley) and implemented it in Helm’s chat store without adding a dependency. **Let the model edit what it will see next. Keep what happened.**

Helm offers the model an index of older rows and their estimated cost. The model can **trim** a bulky result, leaving the call and a locator for the original, or **collapse** consecutive rows into a note. Helm labels that note as the model’s own summary. I don’t want a paraphrase of my instructions coming back as something I said.

<div class="stp-diagram">

![In-place compaction comparing full preserved transcript against trimmed and collapsed next model request](./diagram-compaction.svg)

</div>

The edit itself is another entry appended to that branch. Helm replays edits when assembling a request. I can fork the conversation before an edit and get a different view of exactly the same shopping trip.

I have two ways to run out of room. The model has a token window and Layer caps the encoded conversation at 2 MiB over IPC. At 1,900,000 bytes or the token safety threshold, Helm can shed old results itself. Even then it protects whole recent rows so the model can finish what it just started.

> **Try to make a screenshot come back**
>
> - Give the request room for one image. Add two screenshots and trim the newer one. The next request should contain neither. Pick the image budget *before* filtering compacted entries.
> - Force the byte limit with tokens to spare. Check that the latest turn stays intact and the original result still opens.

## 4. One tool worth programming

<div class="stp-phone">

![An expanded JavaScript step prints the scheduled jobs guide.](./shot-guide-skills.jpg)

*I asked about Doc comments. Helm looked up how to wait.*

</div>

I could give the model thirty tool definitions. I give it one general-purpose tool, `js`. A program can loop through twenty products and print just the three worth comparing. Calls run in order and failures throw. After a tap that might open a different screen, I want the program to stop and look.

I keep a small fixed budget for the basics and a guide index in the prompt. The long examples live behind `guide()`. A program can fetch one section or check a revision before spending tokens on the whole manual.

```js
const job = "scheduled-jobs"
const rev = guideInfo(job).revision
if (keep.rev !== rev) print(guide(job))
keep.rev = rev
```

Several programs can share `keep` during one run. It can even hold a live function for extracting a price. For the prices themselves, I can save plain JSON in `scratch` on the chat branch and pick it up in another run.

Which model should handle a photo? I get a live inventory from `capabilities().models`, including vision support and context limits where known. For advice about which one I like, I could write a custom `models` guide and enable `allowAgentUpdate` so Helm can revise it as I experiment. I decide which of my skills Helm can edit.

> **Change the manual mid-run**
>
> - Publish a new revision. The next lookup should print it once, even if the old revision is in `keep`.
> - Lock the skill and try writing it through `learn()`. Knowing the name and revision confers no edit rights.

## 5. Put “when” on the message

“Get photos too.” I can wait.

“Wrong store!” I can’t.

If urgency lives on a switch beside Send, changing it for the second message can interrupt a tap to start looking for photos. I store the choice on each message as `Ask(id, text, files, how)`.

While Helm works, Send defaults to **When done** (`AFTER`). A new errand rarely justifies leaving the next turn to figure out whether a tap landed. I can long-press for the next safe stopping point (`NEXT`) or interrupt now (`NOW`).

Dragging changes queue order. Editing a message starts with its existing timing. At a safe boundary the interactive worker takes pending interrupts and next-step messages. When that list is empty and the run finishes, it takes one waiting errand. During a scheduled run, new messages always get `AFTER` so my reply stays out of the job’s instructions.

> **Shuffle the queue while I have the phone**
>
> - Drag the photo request above the correction. The correction still has priority.
> - Send `NOW` during handoff. Every message waits for screen ownership. Returning the app opens that gate, and `AFTER` still waits for completion.

## 6. Where should the next reply land?

A new comment on the party Doc belongs in the conversation where I’m planning the party. A daily digest would get pretty strange if it inherited that chat forever.

I use a **wait** to resume a thread and a **routine** for a standing job with its own approval and history. Underneath, SQLite stores plans, revisions, pending input and run claims. The same alarm and claim machinery wakes the phone and gives one worker the job.

<div class="stp-diagram">

![Shared SQLite job and claim engine splitting into source-chat waits versus fresh or bounded shared routines](./diagram-waits-routines.svg)

</div>

For a quick check-in, `schedule.wait` sets a timer for 5 to 1,800 seconds with exact-alarm access. Each resumption costs a model call. I’d rather spend zero tokens finding out that nothing changed.

For a page with a useful endpoint, I can approve a `schedule.watch` check. Each tick runs fresh QuickJS in a separate `:probe` process. An optional fixed HTTPS GET supplies up to 64 KiB. The script gets 16 MiB of memory, a two-second watchdog and `scratch` scoped to this watch chain. It has no bridge to my apps or Linux.

A quiet tick saves its checkpoint and advances the clock without adding a chat entry. A hit saves the result and marks the wait ready in one transaction. Only then does the model need to wake up.

For an editor that posts useful alerts, I can approve a notification filter in Helm after granting the package in Layer. Layer sends a wakeup. Helm collects and saves the events before acknowledging them. The first accepted match reserves the wait for the original thread.

A standing routine can run on a schedule or a notification. Model runs default to a fresh chat (`NEW_PER_RUN`). With `SHARED`, Helm carries at most nine runs including the current one, cutting history to fit 70% of the token window and 128 KiB. **When I reply, Helm promotes that chat to an ordinary conversation and detaches it.** Tomorrow’s digest can’t inherit my offhand correction as a standing order.

I pin explicitly bound skills and files at proposal time and check length and SHA-256 on read. A script receives frozen `triggerData`. The model sees incoming data labeled untrusted. Anyone who can write a comment can put instructions in it.

> **Make a notification feed fight back**
>
> - Replay an event, then repeat its content under a new event ID. Helm deduplicates both. Send a fresh update at second 14. The batch is still due at second 15.
> - Change the text on every alert. Automatic notification starts still top out at six per routine and twenty overall per rolling hour. Three rapid batches sharing a key can trigger a loop pause before the third starts.

## 7. Let the rejects disappear

<div class="stp-phone">

![Helm reads the Linux guide and runs Python to find Target product images.](./shot-target-photos.jpg)

*The Target search went through Python in Debian.*

</div>

I wanted three photos in the Doc. I didn’t want every candidate in my Downloads folder.

Sometimes the best picture is already on the hidden screen. With a visible preview and control of the display, Helm can capture a frame, an element or a rectangle straight into private storage.

```js
const shot = ui.capture()
copy(shot.path, "linux:source.png")
```

That path is a handle like `helm-cache:<uuid>`. Only the current run can resolve it. For Android, `ui.open` can send a read-only `FileProvider` URI to an exact destination app. Either route skips `/sdcard`. The recipient keeps any copy it makes.

I rejected clipboard image paste because it puts a URI on the shared clipboard, and the editor might read it after I restore the old clip. I can’t reliably reconstruct a rich clip anyway. A successful paste action followed by a 200 ms sleep tells me nothing about whether the picture landed.

> **Close the run before the editor reads**
>
> - An unshared capture should disappear immediately. Give a slow reader up to 60 seconds to open a shared one, within its original 30-minute lifetime.
> - After cleanup, check that the URI grant is gone and the imported picture still opens.

## Ship the trick and the test

A framework earns its keep when everyone wants the same implementation maintained in one place. A stealable pattern earns its keep when different harnesses need to remember the same bug.

Take the lazy reader. I don’t care which storage backend the next harness uses. I want to see what happens when the producer exits one millisecond before the editor opens the file.

</div>
