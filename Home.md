# CK3 Dynasty Map

This wiki records the project's accepted semantic assumptions and research findings. The project remains in research and preparation; these definitions do not claim a finished mod or full runtime acceptance.

Developer workflow: [GUI handoff plans and CLI progress](Handoff-progress) and [model routing](Model-routing). [T-008 / #32](https://github.com/mhaduk/ck3-dynasty-map/issues/32) is planned for a fresh evidence review; no implementation has started.

## Assumptions and definitions

**Dynasty** is one top-level map-menu entry. It opens **Dynasty Realms**, the default subview. Selecting any subview recomputes that view using fresh player and Dynasty context; **Refresh** recomputes the current view. Opening or closing an unrelated menu preserves the active subview without recomputation. Returning from a native map mode starts at Dynasty Realms. The active indicator and legend must identify the selected view and its category meanings.

Let **P** be the valid current player, **D** their Dynasty, **H** the county holder, **S** all ordinary de-facto seniors above H (excluding H), and **T** the highest ruler in that chain (H itself when independent). Evaluate Primary before Secondary; a match to both receives Primary. Neutral means neither positive condition matches, or the county is unheld.

| View | Primary | Secondary, only if not Primary | Neutral |
|---|---|---|---|
| **Dynasty Realms** — where does the Dynasty rule? | T belongs to D | H or any senior in S belongs to D | Neither match, or unheld |
| **Dynasty Holdings** — where does the Dynasty hold counties directly or through vassals? | H belongs to D | Any senior in S belongs to D | Neither match, or unheld |
| **My Realm & Dynasty** — where are the player's subtree and the wider Dynasty? | H is P, or P is in S | H or any senior in S belongs to D, outside the player's subtree | Neither match, or unheld |

The player's subtree includes their vassals even when the player is a vassal. Sibling vassals under the same highest ruler are outside it. Cadet Houses match through shared Dynasty identity. Holders without a Dynasty still require senior checks. Classify each county once and apply its result to every constituent barony, regardless of each baron's Dynasty. De-jure hierarchy is used only for that projection; de-jure claims, occupation, and tributary/suzerain relations do not classify counties.

Invalid player or Dynasty means **unavailable**, with no classification or map-result writes. It does not mean Neutral. Context loss, cleanup, restoration, persistence/removal and safe entry remain separate research gates. Primary/Secondary/Neutral are semantic roles; final colors, contrast, layout, ocean and impassable-land treatment remain visual work. The bounded R-016 pipeline evidence does not establish complete semantic coverage, performance or lifecycle safety. All Dynasties remains deferred.

Definition basis: the reviewed F-003 semantic contract and accepted ADR-008/009/010. Public tracking: [F-003 / #22](https://github.com/mhaduk/ck3-dynasty-map/issues/22), [R-016 research](https://github.com/mhaduk/ck3-dynasty-map/issues/16). F-001 owns presentation; F-002 owns color-source/fallback research. F-003's local specification is accepted although its tracking issue remains open at the inventory cutoff.

## Screenshots and guide

**Guide: TODO.** Prepare release-specific selection, Refresh and return-to-native instructions after the UI and runtime behavior are accepted.

![Temporary user-supplied reference showing pale green territory, surrounding grey land and tan impassable areas](https://github.com/user-attachments/assets/a7e0b506-5f18-4011-b997-71d27b0db868)

This user-supplied screenshot is a temporary appearance reference for native Baronies: pale green territory, grey surrounding land and tan impassable areas. It has no view selector or legend, includes a Paused overlay and has a clipped bottom control. It is not a guide or proof of county classification. The published JPEG export has no EXIF/XMP metadata or device-specific color profile; it uses standard sRGB. Replace with accepted feature screenshots when available.

## AI cost estimates

| Type | Closed tasks (2026-10-23 13:54:50 UTC) | Measured total tokens | Cached input tokens | API-equivalent USD (known models; [Standard rates](https://developers.openai.com/api/docs/pricing), checked 2026-10-23) | Coverage |
|---|---:|---:|---:|---:|---|
| R | 15 | 106,527,859 | 102,845,824 | $15.38 | Partial: 9/15 tasks measured; missing N/A; unpriced buckets excluded; USD sums before rounding |
| T | 6 | 43,288,810 | 41,414,016 | $7.16 | Partial: 4/6 tasks measured; missing N/A; unpriced buckets excluded; USD sums before rounding |
| F | 0 | N/A | N/A | N/A | No eligible closed tasks; F-001 remains open |
| B | 0 | N/A | N/A | N/A | No eligible closed tasks |

| Group | Task | Measured total tokens | Cached input tokens | API-equivalent USD (known models) | Coverage / source cutoff |
|---|---|---:|---:|---:|---|
| R | [R-001 — Record installed CK3 version and DLC/playset baseline](https://github.com/mhaduk/ck3-dynasty-map/issues/1) | 291,967 | 280,320 | $0.07 | Partial historical counters; Standard short-context estimate; request-level thresholds/cache-write/tier details unavailable; 2026-10-22T13:15:22Z |
| R | [R-002 — Inspect installed map-mode definitions](https://github.com/mhaduk/ck3-dynasty-map/issues/2) | 1,174,620 | 1,142,016 | $0.21 | Partial historical counters; Standard short-context estimate; request-level thresholds/cache-write/tier details unavailable; 2026-10-22T13:15:22Z |
| R | [R-003 — Inspect map-mode GUI and activation/refresh/exit hooks](https://github.com/mhaduk/ck3-dynasty-map/issues/3) | 1,724,643 | 1,694,208 | $0.27 | Partial historical counters; Standard short-context estimate; request-level thresholds/cache-write/tier details unavailable; 2026-10-22T13:15:22Z |
| R | [R-004 — Generate clean script_docs and dump_data_types](https://github.com/mhaduk/ck3-dynasty-map/issues/4) | 458,820 | 450,176 | $0.08 | Partial historical counters; Standard short-context estimate; request-level thresholds/cache-write/tier details unavailable; 2026-10-22T13:15:22Z |
| R | [R-006 — Verify county-to-holder-to-Dynasty scope links](https://github.com/mhaduk/ck3-dynasty-map/issues/6) | 319,413 | 313,984 | $0.05 | Partial historical counters; Standard short-context estimate; request-level thresholds/cache-write/tier details unavailable; 2026-10-22T13:15:22Z |
| R | [R-007 — Verify liege traversal semantics in target build](https://github.com/mhaduk/ck3-dynasty-map/issues/7) | N/A | N/A | N/A | N/A — no measured AI-cost section; not zero |
| R | [R-008 — Verify county-to-de-jure-baronies traversal](https://github.com/mhaduk/ck3-dynasty-map/issues/8) | N/A | N/A | N/A | N/A — no measured AI-cost section; not zero |
| R | [R-010 — Confirm minimal original GUI integration and refresh path](https://github.com/mhaduk/ck3-dynasty-map/issues/10) | N/A | N/A | N/A | N/A — no measured AI-cost section; not zero |
| R | [R-011 — Capture a clean vanilla error-log baseline](https://github.com/mhaduk/ck3-dynasty-map/issues/11) | N/A | N/A | N/A | N/A — no measured AI-cost section; not zero |
| R | [R-012 — Install and configure CK3 Tiger locally](https://github.com/mhaduk/ck3-dynasty-map/issues/12) | N/A | N/A | N/A | N/A — no measured AI-cost section; not zero |
| R | [R-013 — Deferred no-Dynasty local-player fixture and unavailable UI](https://github.com/mhaduk/ck3-dynasty-map/issues/13) | N/A | N/A | N/A | N/A — no measured AI-cost section; not zero |
| R | [R-014 — Inventory CK3 modding documentation and source hierarchy](https://github.com/mhaduk/ck3-dynasty-map/issues/14) | 6,531,439 | 6,255,360 | $0.57 | Partial historical counters; Standard short-context estimate; request-level thresholds/cache-write/tier details unavailable; unpriced codex-auto-review; 2026-10-22T13:15:22Z |
| R | [R-015 — Investigate Clerical Regions as a custom map renderer](https://github.com/mhaduk/ck3-dynasty-map/issues/15) | 12,749,637 | 12,193,152 | $2.83 | Partial historical counters; Standard short-context estimate; request-level thresholds/cache-write/tier details unavailable; unpriced codex-auto-review; 2026-10-22T13:15:22Z |
| R | [R-016 — Historical My Dynasty pipeline validation on CK3 1.20.1.2](https://github.com/mhaduk/ck3-dynasty-map/issues/16) | 67,656,380 | 65,466,752 | $11.05 | Partial historical counters; Standard short-context estimate; request-level thresholds/cache-write/tier details unavailable; unpriced codex-auto-review, unknown; 2026-10-22T13:15:22Z |
| R | [R-017 — Select test character, start year and Dynasty fixtures](https://github.com/mhaduk/ck3-dynasty-map/issues/19) | 15,620,940 | 15,049,856 | $0.24 | Partial historical counters; Standard short-context estimate; request-level thresholds/cache-write/tier details unavailable; unpriced codex-auto-review; 2026-10-22T13:15:22Z |
| T | [T-001 — Incremental agent workflow optimization](https://github.com/mhaduk/ck3-dynasty-map/issues/23) | 26,435,969 | 25,512,704 | $3.64 | Partial historical counters; Standard short-context estimate; request-level thresholds/cache-write/tier details unavailable; unpriced codex-auto-review; 2026-10-22T13:15:22Z |
| T | [T-002 — Per-task AI token accounting and historical backfill](https://github.com/mhaduk/ck3-dynasty-map/issues/24) | 1,902,286 | 1,749,504 | $0.53 | Partial historical counters; Standard short-context estimate; request-level thresholds/cache-write/tier details unavailable; unpriced codex-auto-review; 2026-10-22T13:15:22Z |
| T | [T-005 — Review and rationalize open research tasks](https://github.com/mhaduk/ck3-dynasty-map/issues/27) | N/A | N/A | N/A | N/A — no measured AI-cost section; not zero |
| T | [T-004 — Standardize issue title convention in agent configuration](https://github.com/mhaduk/ck3-dynasty-map/issues/26) | N/A | N/A | N/A | N/A — no attributable counters at 2026-10-23T11:26:53Z; not zero |
| T | [T-007 — Handoff execution plan and CLI progress indicator](https://github.com/mhaduk/ck3-dynasty-map/issues/25) | 4,675,197 | 4,400,128 | $1.24 | Saved response counters through original completion 2026-10-23T11:52:07.855Z; later correction excluded; Standard short-context API estimate; unpriced codex-auto-review; replaces erroneous N/A |
| T | [T-006 — Workflow analysis and model-routing contract](https://github.com/mhaduk/ck3-dynasty-map/issues/28) | 10,275,358 | 9,751,680 | $1.74 | Partial finite saved GUI/CLI response counters through 2026-10-23T13:35:00.379783Z; Standard short-context estimate; unpriced/missing usage excluded; later publication excluded |
| Unclassified | [chore: complete GitHub Community Standards and add open-source license](https://github.com/mhaduk/ck3-dynasty-map/issues/17) | 3,976,814 | 3,786,112 | $0.06 | Partial historical counters; Standard short-context estimate; request-level thresholds/cache-write/tier details unavailable; unpriced codex-auto-review; 2026-10-22T13:15:22Z |
