# CK3 Dynasty Map

This wiki records the project's accepted semantic assumptions and research findings. The project remains in research and preparation; these definitions do not claim a finished mod or full runtime acceptance.

## Assumptions and definitions

**Dynasty** is one map-menu entry with three views. Entering a view recomputes it from the current player and Dynasty context; **Refresh** recomputes the current view. Returning from a native map mode opens Dynasty Realms. Categories have semantic meanings; final colors, contrast, legend and UI behavior are separate presentation work.

Let **P** be the valid current player, **D** their Dynasty, **H** the county holder, **S** all ordinary de-facto seniors above H (excluding H), and **T** the highest ruler in that chain (H itself when independent). Evaluate Primary before Secondary; a match to both receives Primary. Neutral means neither positive condition matches, or the county is unheld.

| View | Primary | Secondary (only if not Primary) | Neutral |
|---|---|---|---|
| **Dynasty Realms** — where does the Dynasty rule? | T belongs to D | H or any senior in S belongs to D | Neither match, or unheld |
| **Dynasty Holdings** — where does the Dynasty hold counties directly or through vassals? | H belongs to D | Any senior in S belongs to D | Neither match, or unheld |
| **My Realm & Dynasty** — where are the player's subtree and the wider Dynasty? | H is P, or P is in S | H or any senior in S belongs to D, outside the player's subtree | Neither match, or unheld |

The player's subtree includes their vassals even when the player is a vassal. Sibling vassals under the same highest ruler are outside it. Cadet Houses match through shared Dynasty identity. Holders without a Dynasty still require senior checks. Classify each county once and apply its result to every constituent barony; de-jure hierarchy is used only for that projection. De-jure claims, occupation, and tributary/suzerain relations do not classify counties.

An invalid player or Dynasty means **unavailable**, with no classification or map-result writes. It does not mean Neutral. Context loss, cleanup, restoration, persistence/removal and safe entry remain open research gates. **All Dynasties** is deferred. Basis: the accepted F-003 semantic contract and ADR-008/009/010; [F-003 / issue #22](https://github.com/mhaduk/ck3-dynasty-map/issues/22), [R-016 / issue #16](https://github.com/mhaduk/ck3-dynasty-map/issues/16). Bounded R-016 evidence does not establish complete semantic coverage, performance or lifecycle safety.

## Screenshots and guide

**Guide: TODO.** Add view selection, Refresh and return-to-native instructions after UI and runtime behavior are accepted.

![Temporary visual reference showing green territory and grey surrounding land; this is not evidence of three-category classification](https://github.com/user-attachments/assets/a7e0b506-5f18-4011-b997-71d27b0db868)

This user-supplied screenshot is a temporary appearance reference for native Baronies: pale green territory, grey surrounding land and tan impassable areas. It has no view selector or legend, includes a Paused overlay and has a clipped bottom control. It is not a guide or proof of county classification. The published JPEG export has no EXIF/XMP metadata or device-specific color profile; it uses standard sRGB. Replace it with accepted feature screenshots when available.

## AI cost estimates

| Type | Closed tasks | Measured total tokens | Cached input tokens | Estimated USD | Coverage |
|---|---:|---:|---:|---|---|
| R | 9 | 106,527,859 | 102,845,824 | N/A | Partial; USD basis unavailable |
| T | 2 | 28,338,255 | 27,262,208 | N/A | Partial; USD basis unavailable |
| F | 0 | N/A | N/A | N/A | No eligible closed tasks; this is not a measured zero |
| B | 0 | N/A | N/A | N/A | No eligible closed tasks; this is not a measured zero |

The closed-issue inventory was checked on **2026-10-22 at 16:38 UTC**; all listed issues remain closed at publication. Counters come from each issue's **AI cost** section and have evidence cutoff **2026-10-22T13:15:22Z**, method **task-ai-cost/1**. These are measured, partial allocations of evidenced turns, not lifetime task totals. Cached input is a subset of input and is not added again to total tokens. USD remains N/A because the applicable Codex billing path and a verifiable credit-to-USD rate could not be established. API prices were not substituted, and no subscription payment or quota cost is inferred. Reasoning tokens are a subset of output.

### R — Research

| Task | Measured total tokens | Cached input tokens | USD | Coverage |
|---|---:|---:|---|---|
| [R-001 — CK3 baseline](https://github.com/mhaduk/ck3-dynasty-map/issues/1) | 291,967 | 280,320 | N/A | Partial |
| [R-002 — Map-mode definitions](https://github.com/mhaduk/ck3-dynasty-map/issues/2) | 1,174,620 | 1,142,016 | N/A | Partial |
| [R-003 — Map GUI and activation lifecycle](https://github.com/mhaduk/ck3-dynasty-map/issues/3) | 1,724,643 | 1,694,208 | N/A | Partial |
| [R-004 — Generated API documentation](https://github.com/mhaduk/ck3-dynasty-map/issues/4) | 458,820 | 450,176 | N/A | Partial |
| [R-006 — County-to-Dynasty scope links](https://github.com/mhaduk/ck3-dynasty-map/issues/6) | 319,413 | 313,984 | N/A | Partial |
| [R-014 — Modding documentation sources](https://github.com/mhaduk/ck3-dynasty-map/issues/14) | 6,531,439 | 6,255,360 | N/A | Partial |
| [R-015 — Clerical Regions](https://github.com/mhaduk/ck3-dynasty-map/issues/15) | 12,749,637 | 12,193,152 | N/A | Partial; closed as not planned |
| [R-016 — Pipeline validation](https://github.com/mhaduk/ck3-dynasty-map/issues/16) | 67,656,380 | 65,466,752 | N/A | Partial; unknown model bucket retained |
| [R-017 — Test scenarios](https://github.com/mhaduk/ck3-dynasty-map/issues/19) | 15,620,940 | 15,049,856 | N/A | Partial |

### T — Tooling

| Task | Measured total tokens | Cached input tokens | USD | Coverage |
|---|---:|---:|---|---|
| [T-001 — Agent workflow optimization](https://github.com/mhaduk/ck3-dynasty-map/issues/23) | 26,435,969 | 25,512,704 | N/A | Partial |
| [T-002 — Token accounting and historical backfill](https://github.com/mhaduk/ck3-dynasty-map/issues/24) | 1,902,286 | 1,749,504 | N/A | Partial; early snapshot excludes later execution, corrections, review and publication |

### F — Features

No eligible closed tasks at the cutoff. Tokens and cost: **N/A**.

### B — Bugs

No eligible closed tasks at the cutoff. Tokens and cost: **N/A**.

### Unclassified closed work and reconciliation

[#17 — Community Standards and license](https://github.com/mhaduk/ck3-dynasty-map/issues/17) has no stable R/T/F/B ID, so it stays outside the four groups: **3,976,814 total tokens**, **3,786,112 cached input tokens**, USD **N/A**, partial coverage. The R/T/F/B subtotal is **134,866,114 total tokens** and **130,108,032 cached input tokens** across 11 tasks. Including #17 gives **138,842,928 total tokens** and **133,894,144 cached input tokens** across 12 closed issues.

R-015 is included for work performed despite its not-planned disposition. Excluded as open at the inventory cutoff: R-005, R-007–R-013 and F-001–F-003. F-003 supplies the definitions, but issue #22 was open. T-003 and deferred F-004 had no eligible closed issue. No eligible closed B task was found. No task IDs are inferred for unclassified work.

[Accounting method and source: T-002 / issue #24](https://github.com/mhaduk/ck3-dynasty-map/issues/24). All USD values remain N/A; later or ambiguous usage is not estimated.