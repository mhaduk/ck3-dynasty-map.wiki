# AI cost

The compact project summary and historical accounting below are moved from Wiki Home without recalculation. T-013 owns the summary format and accounting presentation.

# Compact Wiki AI-cost summary

T-013 delivers five short columns, a bold grand total and one concise caveat. Historical accounting and per-task provenance are unchanged. The reusable renderer preserves supplied group order and supports additional groups. Six focused tests and independent GUI arithmetic/content checks pass.

See [issue #34](https://github.com/mhaduk/ck3-dynasty-map/issues/34) and the [canonical record](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/T-013-wiki-cost-table.md).

## AI costs

| Model | Input | Cached input (subset) | Uncached input | Output | Total tokens | Known-model API-equivalent cost |
|---|---:|---:|---:|---:|---:|---:|
| gpt-6.1-sol | 1554067 | 1477120 | 76947 | 8716 | 1562783 | $0.38876600 |
| gpt-6-luna | 1864646 | 1790976 | 73670 | 13052 | 1877698 | $0.03180276 |
| **Total** | 3418713 | 3268096 | 150617 | 21768 | 3440481 | $0.42056876 |

[GUI context history](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/telemetry/gui-context/T-013.jsonl)

Partial measured coverage: 51 deduplicated responses from one saved GUI session and one CLI session; independently recomputed with exact agreement. Frozen cutoff: 2026-10-24T22:48:14.638Z (2026-10-25 Warsaw). Includes preparation, execution, GUI correction/review and initial closeout work; later accounting, documentation and publication are excluded. Same-day session-metadata search found no linked automatic-review session; missing review usage is N/A, not zero. Session inventory, snapshots, hashes and turn assignments remain private.

Standard API-equivalent prices checked 2026-10-25: per million uncached/cached/output tokens, gpt-6.1-sol $2/$0.10/$10 and gpt-6-luna $0.10/$0.01/$0.50; see [Sol pricing](https://developers.openai.com/api/docs/models/gpt-6.1-sol) and [Luna pricing](https://developers.openai.com/api/docs/models/gpt-6-luna). Maximum request input: 104,256, below 272K; short-context rates apply. Cached input is a subset; reasoning is included in Output. No nonzero cache-write counter was observed; service-tier, regional, tool and other invoice adjustments are not inferred. Both recorded models are priced; historical Wiki unpriced buckets remain unchanged. This is partial known API-equivalent cost, not subscription spending or an invoice.


## Historical task accounting

## AI cost estimates

| Type | Closed tasks | Total tokens | Cached tokens | API cost |
|---|---:|---:|---:|---:|
| R | 15 | 106,527,859 | 102,845,824 | $15.38 |
| T | 18 | 405,933,880 | 396,075,520 | $28.77 |
| F | 3 | 545,740,537 | 531,023,616 | $64.72 |
| B | 0 | N/A | N/A | N/A |
| **Total** | **36** | **1,058,202,276** | **1,029,944,960** | **$108.88** |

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
| T | [T-016 — Player-first public Wiki](https://github.com/mhaduk/ck3-dynasty-map/issues/42) | 30,970,092 | 29,951,744 | $2.23 |
| F | [F-001 — Dynasty map menu and visual contract](https://github.com/mhaduk/ck3-dynasty-map/issues/20) | 156,606,765 | 150,695,296 | $33.04 |
| F | [F-002 — Character-associated Dynasty palette](https://github.com/mhaduk/ck3-dynasty-map/issues/21) | 248,849,744 | 242,958,592 | $16.39 |
| F | [F-004 — Dynasty Map diagnostics hardening](https://github.com/mhaduk/ck3-dynasty-map/issues/29) | 140,284,028 | 137,369,728 | $15.30 |
| Unclassified | [chore: complete GitHub Community Standards and add open-source license](https://github.com/mhaduk/ck3-dynasty-map/issues/17) | 3,976,814 | 3,786,112 | $0.06 |

## Wiki redesign accounting

Historical published values and rounding are retained; T-016 is added once using its unrounded known cost before final display rounding.

## AI costs — GUI verified, finite cutoff

Five saved sources: one GUI, one persistent executor and three fresh reviewer records; 271 attributable responses deduplicated by response identity. Frozen cutoff: 2026-10-26T11:09:24.150Z. Later accounting, publication and closeout work is excluded.

| Model | Input | Cached input (subset) | Uncached input | Output | Total tokens | Known-model API-equivalent cost |
|---|---:|---:|---:|---:|---:|---:|
| gpt-6-luna | 23,184,880 | 22,717,568 | 467,312 | 98,505 | 23,283,385 | $0.32315938 |
| gpt-6.1-sol | 7,651,882 | 7,234,176 | 417,706 | 34,825 | 7,686,707 | $1.90707960 |
| **Total** | **30,836,762** | **29,951,744** | **885,018** | **133,330** | **30,970,092** | **$2.23023898** |

Partial known-model Standard API-equivalent estimate, not subscription spending or an invoice. Prices verified 2026-10-26 against [official API pricing](https://developers.openai.com/api/docs/pricing): Sol $2 input / $0.10 cached / $10 output per million; Luna $0.10 / $0.01 / $0.50. All measured requests are below 272K input, so no long-context multiplier applies. Cached input is a subset of input; reasoning is already included in output. No recorded model is unpriced. Actual processing tier, cache writes, regional/tool adjustments and missing usage are not inferred.

Coverage: five relevant saved sessions were identified and independently recomputed. Two automatic-review sources found in the bounded same-day metadata search concern T-018 and are excluded; no attributable T-016 automatic-review counter source was identified. This is incomplete coverage, not zero usage. The GUI text-size estimate was unavailable because the saved file exceeded that helper’s read limit; usage accounting reads the frozen response counters independently. Private source snapshots, hashes, exact turn assignments and per-response audit remain local. No GUI text-history row was created, so no history link is invented.
