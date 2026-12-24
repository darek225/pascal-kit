# Magnitude license: what it means for shipping the Pascal port

Read from the LICENSE file at the root of the Magnitude source tree used for the port, checked Dec 23, 2026.

## The license

- **Apache License, Version 2.0** (the full standard text, unmodified).
- Copyright holder named in the appendix: **Magnitude AI Inc.** (Copyright 2026).
- The tree contains **no NOTICE file** (checked the root and two levels down). The Apache-2.0 NOTICE condition (section 4(d)) therefore has nothing to attach to in this tree; if a NOTICE file appears in a later version, its contents must be reproduced in anything we distribute.

## The clauses that decide the shipping format

- **Section 2 (copyright grant):** grants the right to reproduce, prepare derivative works, and distribute the work and derivative works in source or object form. A patch set, a set of built binaries, and a public fork are all inside this grant.
- **Section 3 (patent grant):** contributors grant a patent license for claims necessarily infringed by their contributions. It terminates if we file patent litigation over the work. Nothing in the port plan touches this.
- **Section 4 (redistribution conditions), the operative list:**
  - (a) every recipient gets a copy of the Apache-2.0 license;
  - (b) modified files must carry prominent notices stating that we changed them;
  - (c) source distributions must retain the original copyright, patent, trademark, and attribution notices;
  - (d) NOTICE reproduction, not triggered by this tree (see above).
- **Section 6 (trademarks):** the license grants no rights to Magnitude's names or marks beyond describing the origin of the work. The port may say it is a port of Magnitude; it may not present itself as Magnitude or as endorsed by Magnitude AI Inc.

## Recommendation: patches plus a build script, same pattern as the DP4A release

All three formats (patches, binaries, fork) are permitted. Patches plus a build script is still the right primary route, for reasons of craft rather than legal necessity:

1. Provenance stays exact. A patch series against a pinned Magnitude version shows precisely what the port changes, which is what section 4(b)'s change-notice condition wants, satisfied structurally rather than by per-file banners.
2. It matches the DP4A release in this kit, so both ports ship the same way and a reader learns one pattern.
3. It avoids redistributing binaries built from a fast-moving target. Magnitude self-updates (the trial install moved 0.3.50 to 0.3.51 mid-run); a pinned version plus patches is the honest unit.

A public fork is the permitted fallback if patch maintenance against upstream churn gets heavy. If the fork route is taken, the conditions are: include the LICENSE file, add prominent change notices to modified files (a port banner at the top of each touched file, plus the devlog), retain all existing attribution notices, and name the fork so it describes origin without claiming to be Magnitude itself.

One process note from the project's own CONTRIBUTING.md: contributions run through GitHub issues and PRs, and the project expects AI-generated content to be paired with human-written descriptions in issues and PRs. That shapes the upstream outreach and any PR we file; it is their stated preference, on record in the repo.
