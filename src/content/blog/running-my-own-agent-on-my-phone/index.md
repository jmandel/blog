---
title: "Running my own agent on my phone"
subtitle: "I built an Android agent for my own phone, use it for real errands, and have a second agent improve it from the logs."
date: 2027-01-01T12:00:00
added_at: 2027-01-01
slug: running-my-own-agent-on-my-phone
banner: ./banner.png
supersedes_linkedin: "https://www.linkedin.com/pulse/running-my-own-agent-phone-josh-mandel-md-l435c"
---

<style>
.own { --ink: #172e30; --muted: #465d5a; --accent: #b44b22; --tint: #f8efe2; }
.own h2 { clear: both; margin-top: 2.3rem; }
.own .own-diagram { clear: both; margin: 1.6rem 0; text-align: center; }
.own .own-diagram p { margin: 0; }
.own .own-diagram img { display: block; width: 100%; max-width: 640px; margin: 0 auto 0.55rem; border-radius: 12px; }
.own .own-diagram em, .own .own-fold em {
  display: block; font-size: 0.85rem; line-height: 1.45; color: var(--muted); font-style: normal;
}
.own .own-fold { clear: both; width: min(94%, 560px); margin: 1.6rem auto; text-align: center; }
.own .own-fold p { margin: 0; }
.own .own-fold img {
  display: block; width: 100%; margin: 0 auto 0.65rem;
  border-radius: 22px; border: 6px solid #182426;
  box-shadow: 0 0 0 2px #77817b, 0 8px 20px rgba(21, 51, 43, 0.18);
}
.own blockquote {
  clear: both; background: var(--tint); border-left: 3px solid var(--accent);
  padding: 0.9rem 1.2rem; border-radius: 0 6px 6px 0; font-style: normal; color: var(--ink);
}
.own blockquote p:first-child { margin-top: 0; }
.own blockquote p:last-child { margin-bottom: 0; }
</style>

<div class="own">

On December 26, I asked the agent on my phone to compare Uber and Lyft for a 90-minute ride from Dunedin to Sarasota the next afternoon. While I kept using the phone, it swept 30-minute departure times from noon to 5 p.m., checking all 11 slots in both apps off-screen. The run took about 12 minutes. Uber was cheaper at 10 of the 11 departure times, so I had it book 1 p.m.: $78.94 on UberX versus $96.99 on Lyft.

Both apps were signed in on my phone, so my agent could check them both.

<div class="own-diagram">

![Line chart of December 27 Dunedin to Sarasota advance ride quotes across 11 half-hour slots from noon to 5 p.m., showing UberX cheaper than Lyft Standard at 10 of 11 times and highlighting the booked 1:00 p.m. UberX slot at $78.94 versus $96.98.](./diagram-uber-lyft.svg)

*All 11 advance quotes Helm gathered off-screen across Uber and Lyft on December 26 (Lyft ticked up a penny to $96.99 at booking time).*

</div>

## What Helm is

Helm is an Android harness I built with coding agents starting December 21, 2026—about 200 commits by January 1. A harness is the software around a model: the tools, instructions, and memory it gets, and the decisions about what it can touch.

Alongside off-screen app control and phone calls, Helm has a browser, a small Linux machine, notification and screen watches, schedules, and short written guides called skills. Most errands ran on GPT-6.3-Astra through my ChatGPT plan. One person can now build this and shape it to fit ([technical write-up](/blog/posts/steal-the-pattern-write-the-harness/)).

## Running my signed-in apps off-screen

Helm runs the apps already signed in on my phone on an off-screen display, leaving my screen free while it works.

Between December 31 and January 1, I gave it a seven-item grocery list for my usual store and brands. Working off-screen in Instacart, it filled the cart from Buy It Again in about five minutes. I pointed it at the 326 recipes on my website. It suggested Green Goddess Roasted Chicken (Melissa Clark, NYT Cooking) because chicken, yogurt, broccoli, and spinach were already in the cart, then added basil, scallions, chives, garlic, and a lime.

The next morning, it tracked the shopper and took extra scallions when chives were out. When an extra yogurt arrived despite my having asked to leave it out, Helm opened Instacart’s support chat off-screen, explained the problem to a person, and got a $7.91 refund. One thread ran from my recipe box to a person shopping in a store—and on to customer support.

On December 30, Helm checked my family in for a flight, inspected all three boarding passes, and warned me that mine lacked TSA PreCheck even though my traveler number was on file. That gave me a day to handle it at the counter. The next day, I couldn’t remember where my brother had sent a birthday greeting for our daughter. Helm searched across half a dozen messaging apps, found it in Google Chat, quoted it, and pulled up the video.

## Built for the phone I carry

I carry a Pixel 11 Pro Fold. Open, my chat sits on the left and Helm’s off-screen app runs live on the right, captioned “Live. Touch it to take over.” “Open on phone” pulls the app onto my main screen. The same pane can show Helm’s browser, files, a live call, or its plan, sized to fit from the start.

<div class="own-fold">

![Helm unfolded on a Pixel 11 Pro Fold showing the birthday chat on the left beside a live Google Docs shopping guide on the right.](./shot-live-preview.jpg)

*Helm editing a shared shopping guide on the right while we talk on the left.*

</div>

The divider snaps to the fold. Folded, each view fills the screen and keeps my place. Half-open, the live view sits above the hinge and the chat below. Background work lights an indicator instead of pulling focus.

On December 30, I complained that off-vertical scrolling in my chat list was being read as a sideways swipe on a row. We found the cause in a minute and committed the fix 16 minutes later.

## Calling from my own number

Helm can also place and stay on live phone calls from my number, after I tap to approve each call.

<div class="own-diagram">

![Flow diagram showing a Helm voice call: chat proposes the call, I tap Approve and dial on the approval card, the phone dials from my cellular line, and live call audio runs with live transcript, mid-call notes, and instant takeover anytime.](./diagram-voice-call.svg)

*Every call begins with a tap to approve, dials from my own number, and lets me read along or take over at any moment.*

</div>

On December 30, with my dad in the room and in on it, Helm dialed him from my phone using a clone of my voice generated on the device. They chatted about dinner; then Helm said what it was. My dad’s verdict: “I don’t know about the intonation, but the voice and the way it sounds, absolutely.”

Our family rule: a familiar voice is not proof. Hang up and call back on a saved number.

## The metaloop

What excites me most happens after an errand. I use Helm in real life, then have a second agent on my Linux desktop read the trace (the full record of what Helm saw, did, and got back) and improve it.

<div class="own-diagram">

![Four-step closed loop across my phone and Linux desktop: 1. Real errand on Helm, 2. Read the trace over a remote link in Layer, 3. Diagnose and steer with Antigravity, Gemini, Astra, and Opus, and 4. Ship code, primitives, or skills back to the phone.](./diagram-metaloop.svg)

*The closed loop between real phone errands and the desktop agent that reads the traces and ships fixes back to the device.*

</div>

The desktop agent is Google’s Antigravity CLI running Gemini, pulling in GPT-6.3-Astra and Claude Opus for second opinions and coding. Over a remote connection I turn on in Layer, it can read any trace, edit Helm’s code or skills, test, build, and install on my phone.

I’ve started a review more than 20 times, and I did so every day from December 25 to January 1. On December 25, I framed the goal this way:

> “I want to use real world conversations and deep analysis of what the agents had to try and what failed and what was awkward, even if the agent didn’t recognize or explicitly verbalize that it was awkward, so that we can improve over time.”

Just after noon on New Year’s Day, Helm was waiting for a reply in that Instacart support chat. At 12:03, I asked the desktop agent, “how does it wait for responses in Instacart chat?” Reading the live trace, it saw Helm writing waiting code on the spot, guessing words the support person might type.

At 12:05, I wrote, “We need better harness primitives like wait until anything changes as default.” Primitives are an agent’s basic building blocks. At 12:08, I asked for a guide to dealing with people in chat and on calls, noting that store credit is generally fine at shops we use often.

Helm got the refund at 12:11. By 12:18, the updated app was on my phone with a primitive that waits until the screen changes, plus the new guide: 15 minutes from question to installed fix. Minutes later, we refined it using notes Helm had written for itself the afternoon before about phoning restaurants.

On December 30, Helm dialed my mom from my phone about a nearby sushi restaurant and sat through about 17 seconds of silence after pickup. I asked whether nobody had said hello. In under a minute, the trace confirmed that the voice model was waiting to be spoken to. Within about 13 minutes, a build on my phone spoke first after about two seconds of quiet, with a friendlier greeting.

About 16 minutes later, Helm called her again about another restaurant, this time with all 130 menu listings loaded. She wanted fish cooked well done and nothing with capsaicin. It suggested fried snapper with two sides and told her to confirm with the kitchen.

Half an hour after finding my brother’s video, Helm’s messaging guide noted that people often say “text” for messages in other apps.

Because the trace is complete, the reviewer sees what Helm saw and can install fixes while friction is fresh. Real errands surface problems nobody would think to script, like waiting on support over yogurt or sitting through a long silence after pickup.

I still steer what gets built. On December 29, after a clumsy search for toddler playgrounds, the desktop agent proposed a maps guide and a location tool. I pushed back:

> “Your specific ideas are good but risk missing improvements to general purpose guidance, which can lead to accretions and overfit.”

We dropped both and rewrote a few lines in the general guide to prefer installed apps when location, reviews, or sign-in matter.

## Commercial and open-source harnesses

Commercial harnesses are starting to ship pieces of this. At launch in March 2026, Google’s Gemini operated six apps (Lyft, Uber, Uber Eats, Grubhub, DoorDash, and Starbucks) with a [daily request limit](https://9to5google.com/2026/03/13/gemini-screen-automation-limits/). Since September 2026, it has also been [testing phone calls](https://techcrunch.com/2026/09/24/google-tests-letting-gemini-make-phone-calls-initially-for-us-pixel-owners/) for some US Pixel 11 owners on a paid plan. Those guardrails make sense for a product serving millions of users.

Open-source harnesses sit at the other end, and they carry a different kind of weight. To serve many people across different devices, habits, and threat models, they accumulate configuration layers, compatibility matrices, and compromises in the interface. Even when you can fork one, changing how the tool works usually means working through someone else’s abstractions.

Helm has one user and one phone. It can open any app I use, fit my Fold’s screen without a settings page, and change the same afternoon when an errand turns up friction.

The trade-off is plain: I gave an agent very broad access to my phone, setup requires developer settings most people never open, and when it breaks, I fix it.

It has worked very well for me. I plan to keep using Helm and see what the next grocery run or phone call turns up.

</div>
