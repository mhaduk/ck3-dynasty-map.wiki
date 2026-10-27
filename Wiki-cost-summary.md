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


For the current grouped R/T/F/B project cost rollup and R-009 closeout estimate, see [AI Cost](AI-Cost). The T-013 historical task values above are unchanged.
