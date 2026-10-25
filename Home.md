# CK3 Dynasty Map

This wiki records the project's accepted semantic assumptions and research findings. The project remains in research and preparation; these definitions do not claim a finished mod or full runtime acceptance.

Developer workflow: [GUI handoff plans and CLI progress](Handoff-progress), [model routing](Model-routing), [workflow tools](Workflow-tools), [diagnostic escalation](Diagnostic-review), [GUI context estimates](GUI-context), and the accepted [independent implementation review loop](Implementation-review) from [T-023 / #49](https://github.com/mhaduk/ck3-dynasty-map/issues/49); GUI acceptance and finite-cutoff cost closeout are complete. [T-024 / #50](https://github.com/mhaduk/ck3-dynasty-map/issues/50) adds lightweight execution classification and receipt-only finalization; see [routing guardrails](Implementation-review#t-024-routing-guardrails). T-008, T-009 and T-010 are closed completed records: [#32](https://github.com/mhaduk/ck3-dynasty-map/issues/32), [#35](https://github.com/mhaduk/ck3-dynasty-map/issues/35), [#36](https://github.com/mhaduk/ck3-dynasty-map/issues/36). Remaining workflow candidates are deferred in [T-011](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/T-011-deferred-workflow-optimizations.md) / [#37](https://github.com/mhaduk/ck3-dynasty-map/issues/37); it remains open and unimplemented.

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
| T | 17 | 374,963,788 | 366,123,776 | $26.54 |
| F | 3 | 545,740,537 | 531,023,616 | $64.72 |
| B | 0 | N/A | N/A | N/A |
| **Total** | **35** | **1,027,232,184** | **999,993,216** | **$106.65** |

Totals are approximate and based on measured usage; some historical tasks may have incomplete coverage.

| Group | Task | Measured total tokens | Cached input tokens | API-equivalent USD (known models) |
|---|---|---:|---:|---: |
| R | [R-001 — Record installed CK3 version and DLC/playset baseline](https://github.com/mhaduk/ck3-dynasty-map/issues/1) | 291,967 | 280,320 | $0.07 |
| R | [R-002 — Inspect installed map-mode definitions](https://github.com/mhaduk/ck3-dynasty-map/issues/2) | 1,174,620 | 1,142,016 | $0.21 |
| R | [R-003 — Inspect map-mode GUI and activation/refresh/exit hooks](https://github.com/mhaduk/ck3-dynasty-map/issues/3) | 1,724,643 | 1,694,208 | $0.27 |
| R | [R-004 — Generate clean script_docs and dump_data_types](https://github.com/mhaduk/ck3-dynasty-map/issues/4) | 458,820 | 450,176 | $0.08 |
| R | [R-006 — Verify county-to-holder-to-Dynasty scope links](https://github.com/mhaduk/ck3-dynasty-map/issues/6) | 319,413 | 313,984 | $0.05 |
| R | [R-007 — Verify liege traversal semantics in target build](https://github.com/mhaduk/ck3-dynasty-map/issues/7) | N/A | N/A | N/A |
| R | [R-008 — Verify county-to-de-jure-baronies traversal](https://github.com/mhaduk/ck3-dynasty-map/issues/8) | N/A | N/A | N/A |
| R | [R-010 — Confirm minimal original GUI integration and refresh path](https://github.com/mhaduk/ck3-dynasty-map/issues/10) | N/A | N/A | N/A |
| R | [R-011 — Capture a clean vanilla error-log baseline](https://github.com/mhaduk/ck3-dynasty-map/issues/11) | N/A | N/A | N/A |
| R | [R-012 — Install and configure CK3 Tiger locally](https://github.com/mhaduk/ck3-dynasty-map/issues/12) | N/A | N/A | N/A |
| R | [R-013 — Deferred no-Dynasty local-player fixture and unavailable UI](https://github.com/mhaduk/ck3-dynasty-map/issues/13) | N/A | N/A | N/A |
| R | [R-014 — Inventory CK3 modding documentation and source hierarchy](https://github.com/mhaduk/ck3-dynasty-map/issues/14) | 6,531,439 | 6,255,360 | $0.57 |
| R | [R-015 — Investigate Clerical Regions as a custom map renderer](https://github.com/mhaduk/ck3-dynasty-map/issues/15) | 12,749,637 | 12,193,152 | $2.83 |
| R | [R-016 — Historical My Dynasty pipeline validation on CK3 1.20.1.2](https://github.com/mhaduk/ck3-dynasty-map/issues/16) | 67,656,380 | 65,466,752 | $11.05 |
| R | [R-017 — Select test character, start year and Dynasty fixtures](https://github.com/mhaduk/ck3-dynasty-map/issues/19) | 15,620,940 | 15,049,856 | $0.24 |
| T | [T-001 — Incremental agent workflow optimization](https://github.com/mhaduk/ck3-dynasty-map/issues/23) | 26,435,969 | 25,512,704 | $3.64 |
| T | [T-002 — Per-task AI token accounting and historical backfill](https://github.com/mhaduk/ck3-dynasty-map/issues/24) | 1,902,286 | 1,749,504 | $0.53 |
| T | [T-005 — Review and rationalize open research tasks](https://github.com/mhaduk/ck3-dynasty-map/issues/27) | N/A | N/A | N/A |
| T | [T-004 — Standardize issue title convention in agent configuration](https://github.com/mhaduk/ck3-dynasty-map/issues/26) | N/A | N/A | N/A |
| T | [T-003 — Handoff execution plan and CLI progress indicator](https://github.com/mhaduk/ck3-dynasty-map/issues/25) | 4,675,197 | 4,400,128 | $1.24 |
| T | [T-006 — Workflow analysis and model-routing contract](https://github.com/mhaduk/ck3-dynasty-map/issues/28) | 10,275,358 | 9,751,680 | $1.74 |
| T | [T-008 — Workflow optimization after routing](https://github.com/mhaduk/ck3-dynasty-map/issues/32) | 17,172,634 | 16,623,872 | $0.99 |
| T | [T-009 — Structured preflight evidence](https://github.com/mhaduk/ck3-dynasty-map/issues/35) | 21,427,689 | 20,982,912 | $0.83 |
| T | [T-010 — Finite checkpoint metadata comparison](https://github.com/mhaduk/ck3-dynasty-map/issues/36) | 22,167,566 | 21,597,952 | $1.76 |
| T | [T-015 — Diagnostic escalation and independent external review](https://github.com/mhaduk/ck3-dynasty-map/issues/41) | 8,872,726 | 8,519,936 | $0.61 |
| T | [T-012 — GUI context estimates and handoff presentation](https://github.com/mhaduk/ck3-dynasty-map/issues/33) | 24,722,407 | 24,264,832 | $0.80 |
| T | [T-020 — Visible handoff execution summary](https://github.com/mhaduk/ck3-dynasty-map/issues/46) | 4,751,582 | 4,596,608 | $0.37 |
| T | [T-013 — Compact Wiki cost summary](https://github.com/mhaduk/ck3-dynasty-map/issues/34) | 3,440,481 | 3,268,096 | $0.42 |
| T | [T-021 — Post-execution self-review and optimization inventory](https://github.com/mhaduk/ck3-dynasty-map/issues/47) | 23,249,743 | 22,730,624 | $0.95 |
| T | [T-007 — Canonical task registry and GitHub-first creation](https://github.com/mhaduk/ck3-dynasty-map/issues/31) | 3,415,689 | 3,297,792 | $0.72 |
| T | [T-023 — Independent CLI implementation review](https://github.com/mhaduk/ck3-dynasty-map/issues/49) | 182,839,219 | 179,688,832 | $10.78 |
| T | [T-024 — Lightweight execution classification and reasoning-cost guardrails](https://github.com/mhaduk/ck3-dynasty-map/issues/50) | 19,615,242 | 19,138,304 | $1.16 |
| F | [F-001 — Dynasty map menu and visual contract](https://github.com/mhaduk/ck3-dynasty-map/issues/20) | 156,606,765 | 150,695,296 | $33.04 |
| F | [F-002 — Character-associated Dynasty palette](https://github.com/mhaduk/ck3-dynasty-map/issues/21) | 248,849,744 | 242,958,592 | $16.39 |
| F | [F-004 — Dynasty Map diagnostics hardening](https://github.com/mhaduk/ck3-dynasty-map/issues/29) | 140,284,028 | 137,369,728 | $15.30 |
| Unclassified | [chore: complete GitHub Community Standards and add open-source license](https://github.com/mhaduk/ck3-dynasty-map/issues/17) | 3,976,814 | 3,786,112 | $0.06 |
