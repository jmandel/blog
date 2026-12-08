---
title: "Post-Quantum Crypto Will Break SMART Health Cards — and It's a Holiday Miracle!"
subtitle: "NIST's post-quantum deadline forces us past COVID-era limits — unlocking sandboxed WebAssembly codecs and dense offline FHIR QRs."
date: 2026-12-08T12:00:00
added_at: 2026-12-08
slug: rethinking-smart-health-cards
banner: ./banner.png
---

> **TL;DR:** Open the **[SMART Health Cards Lab](https://lab.smarthealth.cards/)**, inspect **[42 childhood vaccine doses in one QR](https://lab.smarthealth.cards/view/#shc2:/b/AgmeGQAAuAAX1HFHkuzDhAOONNZWbkDuFWDynggeyCDcwbp2w7EPcb7NfJrqTjSAJ55HhUtg1hFHwjKHSA76DAdZiVv3BS0XXN54upTgIf9KVYVD86Dy3cg_GTL5WHzLRamV-8Vv0lGYuRdvxT0lQ_wHj5BpKgOvSkAdY_cAhQP3fdu7akAUslpPpY4qDl-4hXsxUVCRPCLMGsfLmdHitH_nyFHQOD6_uj6ybBxf6D-8wQy6b-Sb6TM2eC2UsxKaiETZBkgEfrcRiw3p4oADMOAo4MuzB4VK4gpse5sq0knMr1mbSODgbg3xtfgj63B9g86hz8OXhU-2fjS86voRIsY_NWWu4OWxfhyJoI9MS2IcEKKq5ce768Dc7vf8mtYdXu6-qmTWOnaoQrWEoqJJVha2N7ok261mjUlJw2uOsiNrB3C8qhIqUoXCho__8HB_WIPrGBm72tjCBxDQ01DW2UZ5r4tAftLDULICtqIZJn9k0jAprZf_bYNmL16baKwsleywh-t8KC6ffhedkccKcZV_YBTOZHAzcQtM2BZ0nExJqKR1OUQyp7bVkqVM7B5S-j5jMLNyJarHgxbriWQVhKnF0xEW1105wHDwpV2mGN8na268xcLZBXCiZHoVXR42lXoOeErhkiNwNcZjc3_fSubvXu0OGRMYa6gnmcrPlHnyVpDIGgUcqj_dUvwreOBUvSFaytqQ276sfTssaVJBbG7nCIBAxkb3yJFbiHcPUEeUOn7D61C2AeB0jA)** or **[a full year of menstrual cycle tracking](https://lab.smarthealth.cards/view/#sample=copper-iud)**, try the **[Card Composer](https://lab.smarthealth.cards/compose/)** and **[Squeeze Lab](https://lab.smarthealth.cards/codecs/cycle-log/lab/)**, test **[live and tampered signatures](https://lab.smarthealth.cards/learn/trust/)**, or read the **[draft specs](https://lab.smarthealth.cards/spec/)** and **[source on GitHub](https://github.com/jmandel/shc2-poc)**.

NIST's post-quantum transition guidance gives specifications across the internet—HL7's included—a reason to revisit how they handle cryptographic agility. For SMART Health Cards, which during COVID were designed to fit two to four vaccine doses into a QR code, reopening that envelope unlocks a surprising jump in offline density: with zero custom domain code, a **[42-dose childhood immunization history](https://lab.smarthealth.cards/view/#shc2:/b/AgmeGQAAuAAX1HFHkuzDhAOONNZWbkDuFWDynggeyCDcwbp2w7EPcb7NfJrqTjSAJ55HhUtg1hFHwjKHSA76DAdZiVv3BS0XXN54upTgIf9KVYVD86Dy3cg_GTL5WHzLRamV-8Vv0lGYuRdvxT0lQ_wHj5BpKgOvSkAdY_cAhQP3fdu7akAUslpPpY4qDl-4hXsxUVCRPCLMGsfLmdHitH_nyFHQOD6_uj6ybBxf6D-8wQy6b-Sb6TM2eC2UsxKaiETZBkgEfrcRiw3p4oADMOAo4MuzB4VK4gpse5sq0knMr1mbSODgbg3xtfgj63B9g86hz8OXhU-2fjS86voRIsY_NWWu4OWxfhyJoI9MS2IcEKKq5ce768Dc7vf8mtYdXu6-qmTWOnaoQrWEoqJJVha2N7ok261mjUlJw2uOsiNrB3C8qhIqUoXCho__8HB_WIPrGBm72tjCBxDQ01DW2UZ5r4tAftLDULICtqIZJn9k0jAprZf_bYNmL16baKwsleywh-t8KC6ffhedkccKcZV_YBTOZHAzcQtM2BZ0nExJqKR1OUQyp7bVkqVM7B5S-j5jMLNyJarHgxbriWQVhKnF0xEW1105wHDwpV2mGN8na268xcLZBXCiZHoVXR42lXoOeErhkiNwNcZjc3_fSubvXu0OGRMYa6gnmcrPlHnyVpDIGgUcqj_dUvwreOBUvSFaytqQ276sfTssaVJBbG7nCIBAxkb3yJFbiHcPUEeUOn7D61C2AeB0jA)** packs into **571 bytes**—smaller than four doses used to be—and once you add sandboxed WebAssembly codecs, a single offline QR can carry a full **[International Patient Summary](https://lab.smarthealth.cards/codecs/ips-full/)**, **[a year of menstrual cycle tracking](https://lab.smarthealth.cards/view/#sample=copper-iud)**, or **[two weeks of continuous glucose readings](https://lab.smarthealth.cards/codecs/cgm-agp/)**.

I built [SMART Health Cards Lab](https://lab.smarthealth.cards/) to see how far those ideas hold up in working code. Everything on the site is very much work in progress—an experimental prototype built on synthetic records and public test signing keys, not an HL7 ballot or a finalized standard—meant to make concrete trade-offs something you can scan, click, and test in a browser.

![Scannable QR code encoding 42 childhood vaccine doses in 571 bytes using the universal fhir-generic codec](./qr-immunizations-42.svg)

***42 childhood vaccine doses in 571 bytes, with zero custom domain code.** Scan this QR with a phone camera or [open the card in the viewer](https://lab.smarthealth.cards/view/#shc2:/b/AgmeGQAAuAAX1HFHkuzDhAOONNZWbkDuFWDynggeyCDcwbp2w7EPcb7NfJrqTjSAJ55HhUtg1hFHwjKHSA76DAdZiVv3BS0XXN54upTgIf9KVYVD86Dy3cg_GTL5WHzLRamV-8Vv0lGYuRdvxT0lQ_wHj5BpKgOvSkAdY_cAhQP3fdu7akAUslpPpY4qDl-4hXsxUVCRPCLMGsfLmdHitH_nyFHQOD6_uj6ybBxf6D-8wQy6b-Sb6TM2eC2UsxKaiETZBkgEfrcRiw3p4oADMOAo4MuzB4VK4gpse5sq0knMr1mbSODgbg3xtfgj63B9g86hz8OXhU-2fjS86voRIsY_NWWu4OWxfhyJoI9MS2IcEKKq5ce768Dc7vf8mtYdXu6-qmTWOnaoQrWEoqJJVha2N7ok261mjUlJw2uOsiNrB3C8qhIqUoXCho__8HB_WIPrGBm72tjCBxDQ01DW2UZ5r4tAftLDULICtqIZJn9k0jAprZf_bYNmL16baKwsleywh-t8KC6ffhedkccKcZV_YBTOZHAzcQtM2BZ0nExJqKR1OUQyp7bVkqVM7B5S-j5jMLNyJarHgxbriWQVhKnF0xEW1105wHDwpV2mGN8na268xcLZBXCiZHoVXR42lXoOeErhkiNwNcZjc3_fSubvXu0OGRMYa6gnmcrPlHnyVpDIGgUcqj_dUvwreOBUvSFaytqQ276sfTssaVJBbG7nCIBAxkb3yJFbiHcPUEeUOn7D61C2AeB0jA). All 571 bytes sit after `#` in the URL fragment, so your browser decodes the FHIR Bundle locally and sends nothing to a server.*

## Why revisit SMART Health Cards now

NIST's post-quantum transition guidance—including its December 2026 push to accelerate migration off classical RSA and elliptic-curve signatures—means protocols across the web and across HL7 need a concrete plan for cryptographic updates sooner rather than later. Most online protocols already negotiate algorithms or carry kilobytes of headers without trouble. SMART Health Cards are harder.

During COVID, we designed SMART Health Cards 1.x under intense time pressure so that dozens of EHR vendors, pharmacies, state immunization registries, and wallet apps with very different engineering teams could ship interoperable vaccine cards immediately. We deliberately picked a lowest-common-denominator stack: minified FHIR JSON, compressed with raw DEFLATE, signed with one hard-coded elliptic-curve algorithm (`ES256`), and packed into a QR code.

For a few COVID vaccine doses, that design hit the mark (a four-dose immunization card takes 657 bytes with raw DEFLATE). Look ahead to post-quantum signatures, or try to carry a richer clinical record today, and two limits show up at once:

1. **Post-quantum signatures do not fit inside the original envelope.** SMART Health Cards 1.x hard-coded `ES256` with no algorithm negotiation, and long-lived cards without trusted timestamps become retroactively forgeable if an issuer's public P-256 key can ever be broken. Yet NIST's primary post-quantum signature (`ML-DSA-65`) is **3,309 bytes** on its own—larger than the **2,879-byte** ceiling of the largest possible QR code, and well past the roughly **2,000-byte** zone that scans comfortably off a phone screen.
2. **Raw DEFLATE hits a wall on richer clinical history.** Move beyond a handful of vaccine doses—to an emergency patient summary, an ECG rhythm strip, a two-week glucose trace, or a year of daily patient logs—and raw DEFLATE spills past what a single QR code can hold.

A hat tip goes to **Lloyd McKenzie** for sparking my curiosity on that second point. In standards discussions, whenever someone asks how to share a substantial clinical record, the reflex answer is to put an encrypted file on a server and hand over a [SMART Health Link](https://build.fhir.org/ig/HL7/smart-health-cards-and-links/links-specification.html). Lloyd pushed on the opposite question: *just how much structured clinical data can we pack directly into an offline QR code before we have to shell out to a hosted link?*

Offline QRs have properties a hosted link cannot replace: no server to run or pay for, no link expiration, zero access logs for sensitive personal health data, and reliable reads anywhere—even in an air-gapped emergency room, disaster zone, or dead-spot clinic. And once you open up the card framing for cryptographic agility, you can climb a surprisingly tall density ladder—and make offline QRs and SMART Health Links work better together, too.

## Climbing the density ladder

Across the [codecs in the lab](https://lab.smarthealth.cards/codecs/), offline density scales up in natural steps depending on how much clinical structure a decoder understands.

### No custom domain code: the universal baseline

You do not need a specialty codec to beat raw DEFLATE. Plain FHIR JSON spends most of its bytes repeating structural field names, long code-system URLs, and internal UUID references. By embedding official HL7 FHIR schemas and terminology tables inside the [universal FHIR codec](https://lab.smarthealth.cards/codecs/fhir-generic/) (`fhir-generic`), any FHIR R4–R6 Bundle gets columnar structure and code compression out of the box—which is how those 42 childhood vaccine doses fit into 571 bytes, and why routine lab panels and medication summaries shrink to roughly a third of their raw DEFLATE size (full table on the [evidence page](https://lab.smarthealth.cards/evidence/)).

### Whole clinical summaries: International Patient Summary

An emergency patient summary carries dozens of coded diagnoses, active medications, allergies, and recent labs whose repeated code systems and human-readable display strings push raw DEFLATE well past QR limits. The [International Patient Summary codec](https://lab.smarthealth.cards/codecs/ips-full/) (`ips-full`) ships a clinical terminology pack inside its WebAssembly module so standard SNOMED CT, LOINC, and RxNorm concepts take just a few bytes on the wire while still expanding back to full display labels offline—fitting a polypharmacy emergency summary into **680 bytes**, or a larger cross-border European summary into under **1.5 KB**.

### Personal health logs you never want on a cloud server

Menstrual and reproductive cycle tracking is a textbook case where someone has strong privacy reasons *not* to upload longitudinal data to any cloud service, yet wants to share a clear year of history with a clinician across an exam room by holding up a phone screen.

![Scannable QR code encoding one year of menstrual cycle tracking in 354 bytes](./qr-cycle-year.svg)

***One year of cycle tracking in 354 bytes.** Scan this QR or open the [copper IUD sample in the viewer](https://lab.smarthealth.cards/view/#sample=copper-iud) to decode nearly 700 FHIR resources locally—a record that would take almost 7 KB with raw DEFLATE.*

In the [cycle-log showcase](https://lab.smarthealth.cards/codecs/cycle-log/), that year-long record fits into **354 bytes**, and even a [heavy daily tracker](https://lab.smarthealth.cards/view/#sample=power-tracker) logging temperatures, mucus, test strips, vitals, and medications across all twelve months stays around **1.3 KB**. If you want to see where the bits go, you can [import a calendar file](https://lab.smarthealth.cards/codecs/cycle-log/import/) (`.ics`) locally in your browser, toggle clinical categories in the [Squeeze Lab](https://lab.smarthealth.cards/codecs/cycle-log/lab/), or open [How a card is packed](https://lab.smarthealth.cards/codecs/cycle-log/explain/).

![Decoded one-year menstrual cycle log in the SMART Health Cards Lab viewer, showing the cycle timeline, category mix bar, and interactive day inspector](./shot-cycle-viewer.png)

***What the recipient sees.** Decoding the 354-byte QR locally in the browser reconstructs the full year as a clinical cycle timeline, alongside a Universal FHIR Inspector and raw FHIR JSON.*

### Waveforms and specialty clinical records

Domain-aware codecs pull high-frequency physiological waveforms and structured clinical charts inside a single QR symbol as well:

![Log-scale byte comparison from minified FHIR JSON to raw DEFLATE to SHC2 WebAssembly card across eight clinical domains](./sizes-chart.svg)

***FHIR JSON vs. raw DEFLATE vs. WebAssembly card bytes (log scale).** Across richer summaries, logs, and waveforms, raw DEFLATE lands past the physical QR ceiling, while WebAssembly codecs pull records inside phone-scannable sizes.*

High-frequency device data looks hopeless as verbose FHIR JSON—two weeks of [continuous glucose readings](https://lab.smarthealth.cards/codecs/cgm-agp/) (more than 4,000 sensor values) runs nearly 3 MB—yet smooth glucose trajectories compress into **under 2 KB**, fitting inside one phone-scannable QR alongside Ambulatory Glucose Profile metrics. A [10-second diagnostic ECG](https://lab.smarthealth.cards/codecs/ecg-strip/) fits comfortably as well, predicting smooth waveform samples and reconstructing derived limb leads with exact integer Einthoven math so nothing is rounded or lost.

Structured specialty charts collapse even further: a [14-gene pharmacogenomics panel](https://lab.smarthealth.cards/codecs/pgx-cpic/) with drug-interaction alerts takes **117 bytes**, and a [32-tooth dental and periodontal chart](https://lab.smarthealth.cards/codecs/dental-chart/) takes **441 bytes**. You can explore all sixteen codecs—including [pediatric growth charts](https://lab.smarthealth.cards/codecs/growth-chart/), [digital insurance cards](https://lab.smarthealth.cards/codecs/insurance-card/), [advance directives and POLST](https://lab.smarthealth.cards/codecs/adi-polst/), and [oncology mCODE summaries](https://lab.smarthealth.cards/codecs/oncology-mcode/)—in the [codec directory](https://lab.smarthealth.cards/codecs/) and the [Card Composer](https://lab.smarthealth.cards/compose/).

## Sandboxed WebAssembly codecs, with FHIR on both sides

Historically, squeezing clinical data harder than generic DEFLATE forced an unpleasant choice: either invent a compact binary format and convince every reader app to hard-code it, or wait on a central committee before any new clinical specialty could ship.

Mature **WebAssembly sandboxing** breaks that bottleneck (see [How codecs work](https://lab.smarthealth.cards/learn/codecs/) and the draft [Codec ABI specification](https://lab.smarthealth.cards/spec/codec-abi/)). Instead of hard-coding every clinical schema into reader apps, each card starts with a short codec reference: either a tiny built-in baseline (`raw` pass-through or universal `fhir-generic`) or the `SHA-256` hash of a WebAssembly decoder module. Referencing a codec by hash means any clinical workgroup or specialty community can publish a domain format without central gatekeeping while pinning the exact code that decodes the card—backed in this repo by bit-for-bit reproducible offline Rust builds so anyone can compile the source and verify the same hash.

Every codec is a statically audited WebAssembly module with **zero host imports** running inside an isolated Worker under strict memory, output, and timeout limits. It cannot touch the network, filesystem, clock, or DOM; it can only turn input bytes into FHIR JSON. That gives the design two clean properties:

- **The sandbox—not the signature—protects the reader from hostile bytes.** Because untrusted bytes cannot escape a zero-import pure function, readers verify authenticity *first* and can still let an emergency clinician inspect an unsigned or failed-signature card under a loud, non-dismissible warning banner rather than locking them out behind an error screen.
- **Standard FHIR goes in, and standard FHIR comes out.** Codecs do not invent a parallel non-FHIR data model. Domain codecs validate against [closed FHIR R4 profiles](https://lab.smarthealth.cards/profiles/) derived from upstream HL7 Implementation Guides, hydrate human-readable `Coding.display` labels from embedded lookup tables at zero extra wire cost, and refuse out-of-profile fields rather than silently rounding or coercing clinical data. When a sender trims older history to fit a smaller QR target, it marks the Bundle `SUBSETTED` and can attach a link to the full chart. On the receiving end, every card opens in both specialty clinical views and a **Universal FHIR Inspector** with inline JSON view and copy.

## Cryptographic agility—and offline QRs paired with SMART Health Links

Because a 3,309-byte post-quantum `ML-DSA-65` signature cannot fit inside a 2,879-byte QR code, no single signature mode fits every clinical workflow. Instead of welding one JWS algorithm into the payload format, the card framing separates the **inner card body** from an optional **outer authentication wrapper** (see the [Issuer Auth specification](https://lab.smarthealth.cards/spec/auth/) and test valid and deliberately broken cards on [Trust and verification](https://lab.smarthealth.cards/learn/trust/)):

- **Unsigned (`+0 bytes`):** The default for self-tracked and patient-shared records like a cycle log or home blood pressure diary, where no institutional signature is needed.
- **Hash-listed post-quantum QR (`+41 bytes`):** The issuer publishes salted card hashes in static, privacy-preserving prefix buckets signed with `ML-DSA-65`, giving **post-quantum authenticity plus instant revocation** right inside a standard QR code.
- **Inline signed QR (`+133 bytes`, `ES384`):** Carries a compact elliptic-curve signature verified completely offline via built-in browser WebCrypto, explicitly badged **classical (not quantum-safe)** so strict post-quantum readers can turn it off.
- **Inline post-quantum file or URL (`ML-DSA-65`):** Outside QR codes—in downloadable `.shc2` files and `#shc2:/b/` URLs—cards carry the full post-quantum signature directly inline for air-gapped offline verification.

To be clear about that `ES384` option: under NIST's post-quantum transition guidance, `ES384` and `ES256` sit on the exact same classical sunset clock—moving from P-256 to P-384 buys no extra post-quantum years, and NIST is actively urging earlier migration off both. Including `ES384` in the lab today gives air-gapped readers a compact, native-WebCrypto offline signature during the transition window, and running it alongside `ML-DSA-65` exercises real multi-algorithm agility in live code right now rather than leaving agility theoretical. Meanwhile, NIST is working on smaller post-quantum signatures—including `FN-DSA` (FALCON-512, about 666 bytes) and nine compact candidates that advanced in NIST's additional-signatures competition in May 2026. We do not want to wait on unfinished standards (which is why hash-listed QRs and bound SMART Health Links give post-quantum authenticity today), so carrying an explicit algorithm ID in the wrapper lets a compact post-quantum signature slot cleanly into offline QRs once finalized, without touching card framing or codecs.

This framing also resolves the apparent tension between dense offline QRs and **SMART Health Links**: you do not have to pick one or the other.

![Elena Martinez's offline emergency International Patient Summary decoded in the viewer alongside her bound post-quantum SMART Health Link](./shot-trust-bound.png)

***Self-contained offline, richer online.** Scanning Elena Martinez's 849-byte QR decodes a complete emergency summary directly from the card itself, with no server required. When connectivity is available, tapping the embedded SMART Health Link decrypts her full longitudinal chart, signed with `ML-DSA-65` and cryptographically bound to the `SHA-256` hash of the QR card she presented.*

In Elena Martinez's hybrid demo card (**849 bytes**, linked on [Trust and verification](https://lab.smarthealth.cards/learn/trust/)), an emergency clinician gets her diagnoses, high-criticality allergies, active medications, recent labs, and advance directive **directly from the QR code**, with zero server or network dependency—even if the link host is unreachable or expires years later. One tap when online fetches and decrypts her full longitudinal EHR chart via an embedded SMART Health Link whose `ML-DSA-65` signature commits directly to the `SHA-256` digest of the scanned QR card body (see the [Linked Records specification](https://lab.smarthealth.cards/spec/linked-records/)), preventing a compromised server from swapping in a different record.

## Fast prototyping with AI agents, and what is still open

Two years ago, exploring an architecture like this would have meant writing a conceptual whitepaper and debating hypotheticals; building sixteen binary codecs in `#![no_std]` Rust, closed FHIR profiles, reproducible WebAssembly toolchains, and interactive clinical viewers by hand would have taken months. Today, frontier coding agents made it possible to build and iterate on the entire end-to-end workbench in under a week.

Speed only helps if the prototype stays honest, so most of my steering went into automated guardrails that prevented shortcuts: validating every closed profile and decoded Bundle through the official HL7 FHIR Validator; holding out double-blind out-of-domain FHIR Implementation Guides to catch and remove dictionary overfitting (moving the universal engine strictly to official HL7 schemas and terminology); adding zero-coercion tests so a capillary fingerstick glucose reading is never silently relabeled as an interstitial CGM sensor value; and enforcing deterministic WebAssembly builds across machines.

Plenty of hard questions remain wide open—which is why this is an R&D lab rather than a standards proposal:

- **Real-world phone scanning limits:** Modern phone cameras comfortably scan denser QRs off bright screens than older guidance assumed, but real-world performance varies across cameras, glare, and print. Try the [phone Scan Test](https://lab.smarthealth.cards/scan-test/) on your own device.
- **Decentralized `.wasm` discovery:** Referencing a codec by `SHA-256` removes central registration bottlenecks, but unconfigured readers still need practical conventions (mirrors, well-known paths, cached bundles) to fetch unknown modules safely when online.
- **Clinical review on real EHR data:** Every sample record and benchmark in this lab is synthetic. Testing closed profiles, `SUBSETTED` reduction rules, and clinical displays against real de-identified longitudinal exports—and harmonizing gap concepts into SNOMED CT and LOINC—takes real clinical community review.
- **Registry governance and future offline PQ profiles:** Who stewards a production baseline registry, how codec conformance audits are attested, and which compact post-quantum signature profile takes the offline inline-QR slot once NIST finalizes `FN-DSA` or an additional-signature standard.

Kick the tires at **[lab.smarthealth.cards](https://lab.smarthealth.cards/)**, try breaking the verification banners on **[Trust and verification](https://lab.smarthealth.cards/learn/trust/)**, or browse the **[specs](https://lab.smarthealth.cards/spec/)** and **[code on GitHub](https://github.com/jmandel/shc2-poc)**. If you have tough clinical profiles, longitudinal datasets, or thoughts on post-quantum Health Cards, I would love to hear what you find.

## What it took

I built and iterated on the [shc2-poc repository](https://github.com/jmandel/shc2-poc) over six days (December 3–8, 2026) across 105 commits. This was my first project using Google's tooling—Antigravity (`agy`), with Gemini Neon and friends—as the main drivers across specification design, Rust/WebAssembly codecs, HL7 FHIR profile validation, and the web workbench, and it was really fun.

| Model / role | Conversations & turns | Token usage |
|---|---|---|
| **Gemini 4 Neon (High)** — root coordinator, Rust/WASM engine & codecs, FSH profiles, benchmarks, web build | 261 conversations, 14,345 model turns | 118.3M fresh input · 3.07B cached input · 25.8M output |
| **Claude Opus 5.5 (High)** — Universal FHIR Inspector architecture & viewer UX design | 6 conversations, 233 model turns | 1.21M fresh input · 29.0M cached input · 338K output |
| **Gemini 4 Carbon (High)** — resource-card template migrations, site editorial pass & post drafting | 7 conversations, 150 model turns | 1.56M fresh input · 18.7M cached input · 150K output |
| **Gemini Pro Orchestrator (Argon)** — developer-UX & terminology critique | 1 conversation, 19 model turns | 249K fresh input · 1.55M cached input · 12.7K output |
| **Total (1 root thread with 340 user messages + 268 subagents / swarm workers)** | **269 conversations, 14,747 turns** | **121.3M fresh input · 3.12B cached input (3.24B total prompt) · 26.3M output** |

As usual in long agentic coding runs, the vast majority of prompt token volume comes from models re-reading cached context across multi-step build and test loops. Across those six days, the harness produced and verified 16 WebAssembly/baseline codecs (with bit-for-bit reproducible offline Nix-in-Docker builds), 14 HL7 FHIR Validator 7.0.5–checked FSH profile suites, 9 protocol specifications, 132 executable test vectors, and 678 passing core and web tests (41,710 assertions).
