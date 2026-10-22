# CK3 Dynasty Map

This wiki records the project's accepted semantic assumptions and research findings. The project remains in research and preparation; these definitions do not claim a finished mod or full runtime acceptance.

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

| Type | Closed tasks | Measured total tokens | Cached input tokens | Estimated USD | Coverage |
|---|---:|---:|---:|---|---|
| R | 9 | 106,527,859 | 102,845,824 | $15.3825* | Partial; excludes unpriced model rows |
| T | 2 | 28,338,255 | 27,262,208 | $4.1689* | Partial; excludes unpriced model rows |
| F | 0 | N/A | N/A | N/A | No eligible closed tasks; no measured zero-cost claim |
| B | 0 | N/A | N/A | N/A | No eligible closed tasks; no measured zero-cost claim |

Inventory read window: **2026-10-22T16:38:31+00:00–2026-10-22T16:38:32+00:00**. Closed state comes from the [repository issues](https://github.com/mhaduk/ck3-dynasty-map/issues?q=is%3Aissue+is%3Aclosed), not local completion labels. All included AI-cost counter fragments use evidence cutoff **2026-10-22T13:15:22Z**, method **task-ai-cost/1**. Counts are measured covered usage only; coverage is partial for every included task. Later work, ambiguous attribution and missing history are unestimated. The historical backfill work belongs to T-002 and is excluded from the earlier tasks. Cached input is already inside total tokens. USD values are API-equivalent estimates for priced model rows only, not historical invoices; rows for unpriced models are excluded.

### R — Research

| Task / title | Measured total tokens | Cached input tokens | Estimated USD | Coverage |
|---|---:|---:|---:|---|
| [R-001 — Record installed CK3 version and DLC/playset baseline](https://github.com/mhaduk/ck3-dynasty-map/issues/1) | 291,967 | 280,320 | $0.0683* | Partial |
| [R-002 — Inspect installed map-mode definitions](https://github.com/mhaduk/ck3-dynasty-map/issues/2) | 1,174,620 | 1,142,016 | $0.2115* | Partial |
| [R-003 — Inspect map-mode GUI and activation/refresh/exit hooks](https://github.com/mhaduk/ck3-dynasty-map/issues/3) | 1,724,643 | 1,694,208 | $0.2739* | Partial |
| [R-004 — Generate clean script_docs and dump_data_types](https://github.com/mhaduk/ck3-dynasty-map/issues/4) | 458,820 | 450,176 | $0.0802* | Partial |
| [R-006 — Verify county-to-holder-to-Dynasty scope links](https://github.com/mhaduk/ck3-dynasty-map/issues/6) | 319,413 | 313,984 | $0.0540* | Partial |
| [R-014 — Inventory CK3 modding documentation and source hierarchy](https://github.com/mhaduk/ck3-dynasty-map/issues/14) | 6,531,439 | 6,255,360 | $0.5718* | Partial |
| [R-015 — Investigate Clerical Regions as a custom map renderer](https://github.com/mhaduk/ck3-dynasty-map/issues/15) | 12,749,637 | 12,193,152 | $2.8261* | Partial |
| [R-016 — Historical My Dynasty pipeline validation on CK3 1.20.1.2](https://github.com/mhaduk/ck3-dynasty-map/issues/16) | 67,656,380 | 65,466,752 | $11.0547* | Partial |
| [R-017 — Select test character, start year and Dynasty fixtures](https://github.com/mhaduk/ck3-dynasty-map/issues/19) | 15,620,940 | 15,049,856 | $0.2421* | Partial |

- **R-001:** Only the explicit environment-inventory turn is allocated; shared bootstrap and documentation work remains unallocated.
- **R-002:** Only the explicit definitions-investigation and closure turn is allocated; earlier shared research remains unallocated.
- **R-003:** Only the explicit GUI-investigation and closure turn is allocated; later menu prototypes belong to other research.
- **R-004:** Only the clean generated-document verification turn is allocated; earlier API research overlaps multiple tasks and remains unallocated.
- **R-006:** Only the explicit description-correction investigation is allocated; earlier scope-link work overlaps broader API research. No final assistant response was recorded for that correction turn.
- **R-014:** Includes attributed coordinator, CLI and automatic review work. Shared earlier navigation research is not assigned retrospectively.
- **R-015:** Includes attributed research, follow-ups, rejected approaches and closure review. Subsequent R-009 publication is excluded. Not-planned disposition is preserved.
- **R-016:** Includes attributed probe work, tests, retries and linked automatic reviews. Mixed finalization/planning turns and shared documentation work remain unallocated. The unknown-model bucket contains measured counters without a matching model context.
- **R-017:** Includes research, corrections, reviews, closure and the evidenced failed initial pickup. Shared advance planning with other tasks remains unallocated.

### T — Tooling

| Task / title | Measured total tokens | Cached input tokens | Estimated USD | Coverage |
|---|---:|---:|---:|---|
| [T-001 — Incremental agent workflow optimization](https://github.com/mhaduk/ck3-dynasty-map/issues/23) | 26,435,969 | 25,512,704 | $3.6385* | Partial |
| [T-002 — Per-task AI token accounting and historical backfill](https://github.com/mhaduk/ck3-dynasty-map/issues/24) | 1,902,286 | 1,749,504 | $0.5304* | Partial |

- **T-001:** Includes dedicated optimization planning, implementation, failed reviews, corrections and publication. Earlier workflow work and the subsequent restart prompt remain unallocated.
- **T-002:** early T-002 preparation/execution snapshot only. Later CLI work, T-002-FIX and GUI review/integration are outside this cutoff. No full-task total, currency cost or quota inference. Partial snapshot published at closure; it does not include later execution, correction, review or publication work.

### F — Features

No eligible closed tasks at this cutoff. Token usage and cost are N/A.

### B — Bugs

No eligible closed tasks at this cutoff. Token usage and cost are N/A.

### Unclassified closed work and reconciliation

[#17 — Community Standards and open-source license](https://github.com/mhaduk/ck3-dynasty-map/issues/17) has no stable R/T/F/B ID. Keep its **3,976,814 total tokens**, **3,786,112 cached input tokens**, API-equivalent USD **$0.0572*** for the priced gpt-6-luna row; other model rows remain unpriced. Coverage is partial, and this issue stays separate from the four groups. Its coverage includes the dedicated chore, conflict resolution, integration and linked review; earlier repository setup is excluded.

The R/T/F/B subtotal is **134,866,114 total tokens** and **130,108,032 cached input tokens** across 11 closed tasks. Adding #17 yields **138,842,928 total tokens** and **133,894,144 cached input tokens** across 12 closed issues. The earlier eleven-issue historical subtotal of 136,940,642 tokens plus T-002's 1,902,286-token snapshot equals 138,842,928. T-002 closed at 2026-10-22T16:33:24Z; its snapshot excludes later execution, correction, review and publication work.

Excluded because OPEN: R-005, R-007–R-013 and F-001–F-003. F-003 supplies definitions but contributes no closed-task cost. T-003 and deferred F-004 have no eligible closed issue in this inventory. No eligible closed B task was found. R-015 is included as closed/not planned for work performed, without implying technical acceptance. F and B have no eligible closed tasks; their usage is missing, not measured zero.

### API price basis and formulas

Prices checked **2026-10-22** against the official [OpenAI API pricing page](https://developers.openai.com/api/docs/pricing). These are current Standard API rates for short-context requests, used as a counterfactual API-equivalent estimate for the measured token counts; they are not Codex subscription costs or historical invoices.

| Recorded model | Input per 1M | Cached input per 1M | Output per 1M |
|---|---:|---:|---:|
| gpt-6.1-sol | $2.00 | $0.10 | $10.00 |
| gpt-6-luna | $0.10 | $0.01 | $0.50 |
| codex-auto-review | N/A — no verified API model mapping | N/A | N/A |
| unknown | N/A — model identity absent | N/A | N/A |

For each model, let I = input including cache, C = cached input subset, and O = output including recorded reasoning. Estimated API cost = ((I − C) × input rate + C × cached-input rate + O × output rate) / 1,000,000. Reasoning is already included in output and is not counted twice. Cache-write counts are unavailable and are not estimated.

The grouped totals and task rows marked * sum only model rows with a verified API price. Automatic-review and unknown-model tokens are retained in token totals but excluded from USD. The estimate is therefore partial and should be read as a rough API equivalent for priced, measured usage. OpenAI applies higher rates to requests with more than 272K input tokens; the source data has no per-request context-length breakdown, so those rates cannot be applied reliably.

### Model detail for audit

Every row below has partial evidence coverage. The two unknown-pricing buckets retain their measured tokens without a substituted model.

| Task / issue | Model | Input | Cached input (subset) | Output | Reasoning (subset) | Total | Estimated USD |
|---|---|---:|---:|---:|---:|---:|---|
| R-001 | gpt-6.1-sol | 289,846 | 280,320 | 2,121 | 27 | 291,967 | $0.0683 |
| R-002 | gpt-6.1-sol | 1,170,615 | 1,142,016 | 4,005 | 112 | 1,174,620 | $0.2115 |
| R-003 | gpt-6.1-sol | 1,719,191 | 1,694,208 | 5,452 | 367 | 1,724,643 | $0.2739 |
| R-004 | gpt-6.1-sol | 456,581 | 450,176 | 2,239 | 22 | 458,820 | $0.0802 |
| R-006 | gpt-6.1-sol | 317,945 | 313,984 | 1,468 | 50 | 319,413 | $0.0540 |
| R-014 | codex-auto-review | 144,005 | 123,136 | 557 | 209 | 144,562 | N/A — model price unavailable |
| R-014 | gpt-6-luna | 3,912,519 | 3,780,736 | 24,743 | 8,386 | 3,937,262 | $0.0634 |
| R-014 | gpt-6.1-sol | 2,439,990 | 2,351,488 | 9,625 | 445 | 2,449,615 | $0.5084 |
| R-015 | codex-auto-review | 110,792 | 86,912 | 494 | 236 | 111,286 | N/A — model price unavailable |
| R-015 | gpt-6.1-sol | 12,569,443 | 12,106,240 | 68,908 | 6,824 | 12,638,351 | $2.8261 |
| R-016 | codex-auto-review | 269,453 | 158,336 | 1,508 | 1,020 | 270,961 | N/A — model price unavailable |
| R-016 | gpt-6-luna | 9,087,490 | 8,811,648 | 68,902 | 29,043 | 9,156,392 | $0.1502 |
| R-016 | gpt-6.1-sol | 57,594,042 | 56,097,920 | 230,252 | 44,649 | 57,824,294 | $10.9046 |
| R-016 | unknown | 400,382 | 398,848 | 4,351 | 0 | 404,733 | N/A — model price unavailable |
| #17 (unclassified) | codex-auto-review | 393,445 | 353,152 | 1,599 | 719 | 395,044 | N/A — model price unavailable |
| #17 (unclassified) | gpt-6-luna | 3,561,745 | 3,432,960 | 20,025 | 11,157 | 3,581,770 | $0.0572 |
| R-017 | codex-auto-review | 75,298 | 48,896 | 356 | 123 | 75,654 | N/A — model price unavailable |
| R-017 | gpt-6-luna | 15,451,215 | 15,000,960 | 94,071 | 44,497 | 15,545,286 | $0.2421 |
| T-001 | codex-auto-review | 137,821 | 113,280 | 770 | 459 | 138,591 | N/A — model price unavailable |
| T-001 | gpt-6-luna | 11,314,496 | 10,999,040 | 84,943 | 33,453 | 11,399,439 | $0.1840 |
| T-001 | gpt-6.1-sol | 14,770,525 | 14,400,384 | 127,414 | 36,593 | 14,897,939 | $3.4545 |
| T-002 | codex-auto-review | 130,736 | 107,136 | 802 | 442 | 131,538 | N/A — model price unavailable |
| T-002 | gpt-6.1-sol | 1,757,068 | 1,642,368 | 13,680 | 2,473 | 1,770,748 | $0.5304 |
