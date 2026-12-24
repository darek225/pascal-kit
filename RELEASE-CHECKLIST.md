# Release checklist: gates before the Pascal kit goes public

Update, Dec 24, 2026: Darek approved a scoped v0.1 release. v0.1 ships the llama.cpp slice only (README, PLAYBOOK, presets, license record) under the working title. The gates below stay open and bind v1.0: until they clear, the Magnitude native row stays PENDING and no three-way claim gets made.

- [ ] **Magnitude license read and recorded.** Done as a document: see MAGNITUDE-LICENSE.md (Apache-2.0, Copyright Magnitude AI Inc., no NOTICE file in the tree). Remaining sub-gate: re-check the license file against the exact Magnitude version the port pins at ship time, since the project self-updates.
- [ ] **Magnitude native port: first end-to-end numbers.** The native Pascal build runs a full model end to end and produces decode figures on the battery harness shapes. Until then the README's Magnitude native row stays PENDING and the Vulkan row stays labeled BASELINE TO BEAT.
- [ ] **The three-way run.** llama.cpp (DP4A ported build), Strata, and Magnitude (native) measured on one identical suite on the hardware of record: decode at short and deep context, prefill, quality battery, needles. The README table gets replaced with the three-way record in one pass, not filled in piecemeal.
- [ ] **Magnitude author outreach.** Sent after the end-to-end numbers exist, not before. Two questions in it: upstream contribution vs public fork (their preference shapes the packaging), and whether anyone on their side is already working the Pascal angle. Per the project's CONTRIBUTING.md, the outreach and any PR carry human-written descriptions. Darek sends this himself.
- [ ] **Release name.** "Pascal Inference Kit" is a working title for the local skeleton only. The public name is Darek's call.
- [ ] **Publish go.** Darek's explicit go on the final text and numbers. The DP4A announce post is a separate, still-open decision and is not bundled into this gate.

## Standing rules while the gates are open

- No number enters the README or PLAYBOOK without a measurement record behind it. Single-run observations are labeled as such.
- PENDING cells stay the word PENDING. No estimates dressed as results.
- No internal infrastructure detail in any public-facing draft (no network addresses, no tunnel or host names, no internal paths beyond what a reader needs to reproduce the work).
