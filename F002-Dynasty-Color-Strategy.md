# F-002 — Character-associated Dynasty palette

Issue: [#21](https://github.com/mhaduk/ck3-dynasty-map/issues/21).

## Accepted behavior

The user chose practical current-character-associated variation using the current player’s ordered CoA color1/color2 RGB values. A normal current-character refresh matches all six byte channels to one of 76 complete ordered roster pairs using inclusive ±5 bounds. The pair boxes are disjoint. Twelve roster pairs have no color2; missing or unmatched inputs use exact option-B green (dark 25/105/50, light 145/220/150). No Dynasty-ID lookup, nearest-color matching or persistent registry is used.

The dark mix is 75% color1 + 25% color2, raised to a maximum-channel floor of 40 only when it is below that value; zero maps to 40/40/40. Light moves dark 35% toward white. Half-up byte rounding is used. Charles pair dark/light outputs are 134/59/29 and 176/128/108. The refresh selects once before existing literal writers; no automatic switch hook or timer is added. Observer mode hides custom controls without a valid player. Classification, native header, close/back control, exact F-004 tooltip text and 130x40 host geometry remain unchanged.

![First Dynasty entry and Dynasty Realms tooltip](https://raw.githubusercontent.com/mhaduk/ck3-dynasty-map/research/native-menu-alternative/docs/images/f002/first-entry-dynasty-realms-tooltip.png)

![Different character palette](https://raw.githubusercontent.com/mhaduk/ck3-dynasty-map/research/native-menu-alternative/docs/images/f002/multiple-character-colors.png)

![Accepted map and unobscured compact menu; presentation only](https://raw.githubusercontent.com/mhaduk/ck3-dynasty-map/research/native-menu-alternative/docs/images/f002/accepted-menu-unobscured.png)


The user reports color variation across many characters, correct observer behavior, and that the requested behavior works. These are bounded observations. The first screenshot documents the first-entry brown map and tooltip; the second shows a different palette.

## Evidence and limits


A separate transparent top-of-viewport diagnostic overlay remains in the accepted source. It exposes cached-ID/channel diagnostics and only the known Charles pair-2 and option-B swatch examples; it is not a 76-row palette legend. The screenshot evidence does not establish that this top overlay rendered or verify its placement. It was authorized and remains; this closeout does not remove it or claim visual acceptance for it.

The accepted source is the hash-pinned 10-file source52 payload, installed and byte-equal in installation53. Startup54 passed. The user accepted the first-entry behavior at 55. Runtime56 accepted the framing and arithmetic of three native summaries with 4,703 rows each, not a classification census.

The palette table is derived from a frozen roster SHA-256 `3142d65d5217c40cb015bc7c66275695ebb5c618dd243a13182aebc1de0e186c`; this Wiki omits raw Dynasty IDs and vanilla source dumps. The literal word `red` is not treated as 255 RGB. The tolerance is a matching allowance, not a claim about engine rounding. Missing-slot normalization remains unknown.

No full 76-pair runtime census, exact per-character stored/rendered pixel proof, performance benchmark, save/removal safety, or shared-RGB restoration claim is made. The user alone operates CK3. See [the canonical F-002 record](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/F-002-dynasty-color-strategy.md).

## AI-cost estimate

| Model | Input | Cached input (subset) | Uncached input | Output | Total tokens | Known-model API-equivalent cost |
|---|---:|---:|---:|---:|---:|---:|
| `codex-auto-review` | 21,580 | 6,016 | 15,564 | 134 | 21,714 | N/A — unpriced model |
| `gpt-6-luna` | 169,742,951 | 165,842,560 | 3,900,391 | 1,024,175 | 170,767,126 | $2.56055220 |
| `gpt-6.1-sol` | 77,868,017 | 77,110,016 | 758,001 | 192,887 | 78,060,904 | $13.82554320 |
| **Total** | **247,632,548** | **242,958,592** | **4,673,956** | **1,217,196** | **248,849,744** | **$16.38609540** |

**Coverage:** partial finite cutoff 2026-10-24 21:27:16 UTC. The inventory includes 3 identified GUI session files, 31 identified Luna CLI session files, and one linked automatic-review session, with 140 attributed turns and 2,212 assigned response records. The mapping selects turns by explicit F-002 task IDs and unlabeled continuations bounded by F-002 turns. Forty-three response records in those mixed-task source files remain unassigned; one unlabeled Luna turn also remains excluded. Earlier unrelated sessions before the first F-002 activity were not assigned. The current closeout preparation after the frozen cutoff, GUI review, and publication are excluded.

**Pricing:** current official OpenAI Standard rates checked 2026-10-24. `gpt-6.1-sol` rates per million: short input $2.00, cached $0.10, output $10.00; long input $4.00, cached $0.20, output $15.00. `gpt-6-luna`: short $0.10, $0.01, $0.50; long $0.20, $0.02, $0.75. The long-context tier applies above 272,000 input tokens per request; 72 Sol requests qualified and no Luna request did. Cached input is a subset; uncached input is input minus cached. Reasoning tokens are already included in Output.



Aggregate saved-text estimates through handoff 48: [F-002 GUI context history](https://raw.githubusercontent.com/mhaduk/ck3-dynasty-map/research/native-menu-alternative/docs/telemetry/gui-context/F-002.jsonl). This is not token-usage or cost evidence.

Pricing sources: [OpenAI API pricing](https://developers.openai.com/api/docs/pricing), [gpt-6.1-sol rates](https://developers.openai.com/api/docs/models/gpt-6.1-sol), and [gpt-6-luna rates](https://developers.openai.com/api/docs/models/gpt-6-luna), checked 2026-10-24.

The recorded `codex-auto-review` identifier is not priced in the official model tables and remains visibly unpriced. Cache-write counters and actual service tier/region are unavailable, so these are rough API-equivalent estimates for measured usage, not API spend or subscription cost. N/A model cost contributes $0 only to the known-dollar sum; missing usage is never treated as zero.

Private mapping, session-prefix hashes, response-level audit, and independent recomputation are in this handoff’s `cost-mapping.json`, `cost-inventory-private.json`, `cost-audit.json`, and `cost-account.json`.


The finite cutoff is 2026-10-24 21:27:16 UTC. This is a partial API-equivalent estimate, not actual API or subscription spend. Follow-up closeout preparation, review and publication are excluded.
