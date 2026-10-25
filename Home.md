# CK3 Dynasty Map

This wiki records the project's accepted semantic assumptions and research findings. The project remains in research and preparation; these definitions do not claim a finished mod or full runtime acceptance.

Developer workflow: [GUI handoff plans and CLI progress](Handoff-progress), [model routing](Model-routing) and [workflow tools](Workflow-tools), and [diagnostic escalation](Diagnostic-review), and [GUI context estimates](GUI-context). T-008, T-009 and T-010 are closed completed records: [#32](https://github.com/mhaduk/ck3-dynasty-map/issues/32), [#35](https://github.com/mhaduk/ck3-dynasty-map/issues/35), [#36](https://github.com/mhaduk/ck3-dynasty-map/issues/36). Remaining workflow candidates are deferred in [T-011](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/T-011-deferred-workflow-optimizations.md) / [#37](https://github.com/mhaduk/ck3-dynasty-map/issues/37); it remains open and unimplemented.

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

Definition basis: the reviewed F-003 semantic contract and accepted ADR-008/009/010. Public tracking: [F-003 / #22](https://github.com/mhaduk/ck3-dynasty-map/issues/22), [R-016 research](https://github.com/mhaduk/ck3-dynasty-map/issues/16). F-001 owns presentation; F-002 now records the user-accepted approximate current-character palette and exact green fallback, with the remaining RGB, missing-slot and removal-safety limits in its [closeout record](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/F-002-dynasty-color-strategy.md). F-003's local specification is accepted although its tracking issue remains open at the inventory cutoff.

## Screenshots and guide

**Guides:** [F-001 map painting, usage, tests and limits](F001-Map-Painting) and [F-004 diagnostics and modifier gestures](F004-Diagnostics). These describe bounded evidence and keep diagnostic/lifecycle limits explicit.

![Temporary user-supplied reference showing pale green territory, surrounding grey land and tan impassable areas](https://github.com/user-attachments/assets/a7e0b506-5f18-4011-b997-71d27b0db868)

This user-supplied screenshot is a temporary appearance reference for native Baronies: pale green territory, grey surrounding land and tan impassable areas. It has no view selector or legend, includes a Paused overlay and has a clipped bottom control. It is not a guide or proof of county classification. The published JPEG export has no EXIF/XMP metadata or device-specific color profile; it uses standard sRGB. Replace with accepted feature screenshots when available.

## F-002 accepted color strategy

The current player’s ordered CoA colors select one of 76 complete ordered RGB pairs by six inclusive ±5 byte-channel ranges. The 12 roster entries without color2 and every unknown pair use exact option-B green. The current-character refresh selects once before painting; observer mode hides custom controls when there is no valid player. The user reports the colors work across many characters and observer behavior is correct. The first supplied screenshot shows the accepted brown Dynasty Realms map/tooltip; another shows a different palette. This is an approximate character-associated palette, not a Dynasty-ID color or continuity guarantee. The separately authorized top viewport diagnostic overlay remains in source; it shows channel/cache diagnostics and only Charles pair-2/option-B swatch examples. Its render and placement were not visually established. No full-pair census, missing-slot normalization, exact stored-pixel, performance, or save/removal-safety claim is made. See [F-002 / #21](https://github.com/mhaduk/ck3-dynasty-map/issues/21) and the [canonical record](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/F-002-dynasty-color-strategy.md).

![Accepted first Dynasty entry and tooltip](https://raw.githubusercontent.com/mhaduk/ck3-dynasty-map/research/native-menu-alternative/docs/images/f002/first-entry-dynasty-realms-tooltip.png)

![Different character palette](https://raw.githubusercontent.com/mhaduk/ck3-dynasty-map/research/native-menu-alternative/docs/images/f002/multiple-character-colors.png)

[Task registry and GitHub-first creation](Task-registry) lists all canonical IDs and the T-003/T-007 reconciliation.

## AI cost estimates

| Type | Closed tasks | Total tokens | Cached tokens | API cost |
|---|---:|---:|---:|---:|
| R | 15 | 106,527,859 | 102,845,824 | $15.38 |
| T | 15 | 172,509,327 | 167,296,640 | $14.61 |
| F | 3 | 545,740,537 | 531,023,616 | $64.72 |
| B | 0 | N/A | N/A | N/A |
| **Total** | **33** | **824,777,723** | **801,166,080** | **$94.71** |

Totals are approximate and based on measured usage; some historical tasks may have incomplete coverage.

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
| T | [T-003 — Handoff execution plan and CLI progress indicator](https://github.com/mhaduk/ck3-dynasty-map/issues/25) | 4,675,197 | 4,400,128 | $1.24 | Saved response counters through original completion 2026-10-23T11:52:07.855Z; later correction excluded; Standard short-context API estimate; unpriced codex-auto-review; replaces erroneous N/A |
| T | [T-006 — Workflow analysis and model-routing contract](https://github.com/mhaduk/ck3-dynasty-map/issues/28) | 10,275,358 | 9,751,680 | $1.74 | Partial finite saved GUI/CLI response counters through 2026-10-23T13:35:00.379783Z; Standard short-context estimate; unpriced/missing usage excluded; later publication excluded |
| T | [T-008 — Workflow optimization after routing](https://github.com/mhaduk/ck3-dynasty-map/issues/32) | 17,172,634 | 16,623,872 | $0.99 | Partial saved GUI/CLI counters through 2026-10-23T17:39:01.530464Z; Standard rates checked 2026-10-23; later closeout excluded |
| T | [T-009 — Structured preflight evidence](https://github.com/mhaduk/ck3-dynasty-map/issues/35) | 21,427,689 | 20,982,912 | $0.83 | Partial saved GUI/CLI counters through 2026-10-23T18:16:57.841333Z; Standard rates checked 2026-10-23; mixed planning and later closeout excluded |
| T | [T-010 — Finite checkpoint metadata comparison](https://github.com/mhaduk/ck3-dynasty-map/issues/36) | 22,167,566 | 21,597,952 | $1.76 | Partial saved GUI/CLI counters through 2026-10-23T19:06:57.266616Z; 14 Sol requests priced at long-context rates individually; later closeout excluded |
| T | [T-015 — Diagnostic escalation and independent external review](https://github.com/mhaduk/ck3-dynasty-map/issues/41) | 8,872,726 | 8,519,936 | $0.61 | Partial finite cutoff 2026-10-24T12:12:05Z; 118 mapped responses from one GUI and two CLI sessions; automatic-review counters unavailable; all requests below long-context threshold; API-equivalent Standard rates checked 2026-10-24 |
| T | [T-012 — GUI context estimates and handoff presentation](https://github.com/mhaduk/ck3-dynasty-map/issues/33) | 24,722,407 | 24,264,832 | $0.80 | Partial: 178 responses, one GUI and one CLI; cutoff 2026-10-24T13:00:08.440Z; unavailable review counters and later closeout excluded; Standard short prices checked 2026-10-24 |
| T | [T-020 — Visible handoff execution summary](https://github.com/mhaduk/ck3-dynasty-map/issues/46) | 4,751,582 | 4,596,608 | $0.37 | Partial: 78 responses from one GUI and one CLI; cutoff 2026-10-24T22:37:32.937Z; reconciliation and later closeout excluded; Standard short rates checked 2026-10-25; see [per-model table](Handoff-progress#ai-costs) |
| T | [T-013 — Compact Wiki cost summary](https://github.com/mhaduk/ck3-dynasty-map/issues/34) | 3,440,481 | 3,268,096 | $0.42 | Partial: 51 saved GUI/CLI responses; cutoff 2026-10-24T22:48:14.638Z; later publication excluded; Standard short rates checked 2026-10-25; [per-model table](Wiki-cost-summary#ai-costs) |
| T | [T-021 — Post-execution self-review and optimization inventory](https://github.com/mhaduk/ck3-dynasty-map/issues/47) | 23,249,743 | 22,730,624 | $0.95 | Existing accepted finite-cutoff account 2026-10-25T07:44:59.893Z; partial GUI/two-CLI coverage; linked review unavailable; preserved $0.95229018 known cost |
| T | [T-007 — Canonical task registry and GitHub-first creation](https://github.com/mhaduk/ck3-dynasty-map/issues/31) | 3,415,689 | 3,297,792 | $0.72 | Partial: 36 responses, one GUI session; cutoff 2026-10-25T08:07:33.096Z; later reporting/publication excluded; review unavailable; [per-model account](Task-registry#ai-costs) |
| F | [F-001 — Dynasty map menu and visual contract](https://github.com/mhaduk/ck3-dynasty-map/issues/20) | 156,606,765 | 150,695,296 | $33.04 | Partial; one unknown model and four unpriced review responses; cutoff 2026-10-23T20:25:32.055275Z; request-level Sol long-context rates applied |
| F | [F-002 — Character-associated Dynasty palette](https://github.com/mhaduk/ck3-dynasty-map/issues/21) | 248,849,744 | 242,958,592 | $16.39 | Partial finite cutoff 2026-10-24 21:27:16 UTC; 3 GUI session files, 31 CLI session files and one automatic review; 43 mixed-source responses unassigned; `codex-auto-review` unpriced; 72 Sol requests priced at long-context rates; cache writes/service tier unavailable |
| F | [F-004 — Dynasty Map diagnostics hardening](https://github.com/mhaduk/ck3-dynasty-map/issues/29) | 140,284,028 | 137,369,728 | $15.30 | Partial finite cutoff 2026-10-24 11:20 UTC; 944 responses assigned from mapped GUI/CLI/review turns; four GUI responses unallocated; `codex-auto-review` unpriced; 126 Sol requests priced at long-context rates; external advice counters unavailable |
| Unclassified | [chore: complete GitHub Community Standards and add open-source license](https://github.com/mhaduk/ck3-dynasty-map/issues/17) | 3,976,814 | 3,786,112 | $0.06 | Partial historical counters; Standard short-context estimate; request-level thresholds/cache-write/tier details unavailable; unpriced codex-auto-review; 2026-10-22T13:15:22Z |
