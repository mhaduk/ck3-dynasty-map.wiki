# GUI handoff plans and CLI progress

T-003 / [issue #25](https://github.com/mhaduk/ck3-dynasty-map/issues/25) is complete after independent GUI review on 2026-10-23. All 36 handoff tests pass. T-007/#31 restored the original T-003 identity on 2026-10-25 after a later rename collided with #31. The earlier Wiki task was never registered; its original local record and frozen progress receipts remain preserved. Historical T007 handoff IDs refer to this progress work, not registry synchronization.

As the final preparation step, the coordinator supplies 1–20 major milestones after settling scope, permissions, outputs and checks. Use logical stages such as preparation, validation, review and final handoff. Include cleanup or publication only when required and authorized. The plan grants no additional permission.

Freeze one JSON plan through `handoff.py create --execution-plan` or a single fenced JSON object in the task description:

```json
{"execution_plan":{"total_steps":3,"steps":[{"id":"prepare","label":"Prepare bounded change"},{"id":"verify","label":"Validate and review change"},{"id":"handoff","label":"Finalize evidence and handoff"}]}}
```

The `--execution-plan` argument takes the inner object containing `total_steps` and `steps`. IDs must be unique lowercase identifiers; labels must be readable single lines. The helper validates the plan before READY. Existing planless handoffs remain compatible; CLI must not invent a plan for them.

CLI uses the supplied IDs with `progress <ID> --owner <owner> --revision <N> --start <milestone>` and `--done <milestone>`. Concrete commands remain the worker's responsibility. Normal command output appears between compact bars:

```text
●  T-003 [███████████████░░░░░░░░░░░░░░░] ~50% — milestone boundary
```

Current and completed IDs persist across interruptions. One stage is current at a time. Repeated current starts or completed finishes at the current revision are silent no-ops; stale revisions are rejected. Keep the last percentage throughout long stages. There is no ETA, elapsed-time display, timer or fabricated within-stage progress.

The percentage is the maximum of the prior display and the completed-stage fraction, capped at 99 before completion. Only completion of every stage and the existing result/check/provenance gates permits 100%, labelled CLI complete with GUI review pending. GUI acceptance and parent completion remain separate.

For unexpected major work within the frozen scope, `progress --amend '<replacement plan JSON>' --reason '<justification>'` can adapt labels or append necessary stages. Retain existing IDs/order and the 20-stage cap. Original scope and plan remain frozen; status records each amendment. The display never decreases. Intent and necessity still require review; changed scope requires a new handoff.

Failure retains progress below 100. Restart uses the same owner and current revision. Explicit coordinator retry archives the prior attempt, clears current/completed IDs, and retains amendments and the displayed high-water mark; every stage must pass again. Completed or consumed tasks reject progress writes. Owner, revision, locks, safe paths, frozen inputs and publication permissions retain their existing safeguards.

See the [full workflow](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/CODEX_WORKFLOW.md#gui-execution-plan-and-cli-progress) and [accepted task record](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/T-007-handoff-progress.md). Offline coverage includes plan validation, amendments, restart, retry, concurrency, interrupted writes, early-completion rejection and a full temporary-root demonstration. T-003 accounting was corrected from 56 saved response records: 4,675,197 total tokens, including 4,400,128 cached input. Known-model Standard API-equivalent usage is about $1.24; automatic review is measured but unpriced. The cutoff is original completion (2026-10-23T11:52:07.855Z); later correction work is excluded. See the canonical record for per-model counters and pricing limits. No CK3 action or measured savings is claimed.

T-012 / [#33](https://github.com/mhaduk/ck3-dynasty-map/issues/33) updates presentation to the canonical 30-cell Unicode bar, readable parent task and green ANSI bullet on color-capable terminals; uncolored output uses the same glyph. Relay meaningful persisted transitions in standalone commentary without ANSI. All original milestone/lifecycle semantics remain unchanged. GUI independently verified 82 affected tests. Handoffs also show actual frozen step count beside the approximate time range; see [GUI context estimates](GUI-context) for calibration and limits.

## Visible execution summary — T-020

Before CLI execution, append a `Plan of execution` row after the existing five
handoff rows. Its value cell contains 1–10 concise bullets describing intended
work in order, including decisive source checks and validation. GUI prepares it
in the same pass as the frozen plan. `create --plan-summary` stores authored
text, ordered milestone-ID groups and the canonical-plan fingerprint; the
formatter rejects stale, incomplete or reordered mappings. More than ten
milestones require meaningful grouping. Legacy planless handoffs keep five rows.
No second progress state, extra model/CLI round trip or confirmation is added.
Semantic quality remains a GUI review responsibility.

GUI accepted T-020 after 54 independent tests and a direct correction of stale
five-row/last-row instructions. See [#46](https://github.com/mhaduk/ck3-dynasty-map/issues/46)
and the [canonical record](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/T-020-handoff-execution-plan.md).

## AI costs

| Model | Input | Cached input (subset) | Uncached input | Output | Total tokens | Known-model API-equivalent cost |
|---|---:|---:|---:|---:|---:|---:|
| gpt-6.1-sol | 1533611 | 1473408 | 60203 | 5379 | 1538990 | $0.32153680 |
| gpt-6-luna | 3194146 | 3123200 | 70946 | 18446 | 3212592 | $0.04754960 |
| **Total** | 4727757 | 4596608 | 131149 | 23825 | 4751582 | $0.36908640 |

[GUI context history](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/telemetry/gui-context/T-020.jsonl)

Partial measured coverage: 78 deduplicated response counters from one saved GUI session
and one CLI session, independently recomputed with exact agreement. Frozen cutoff:
2026-10-24T22:37:32.937Z (2026-10-25 00:37:32 Warsaw). Includes initial T-020
planning, delegation, implementation and GUI review/correction. Excludes intervening
repository reconciliation turns and this later accounting/documentation/publication.
Same-day metadata inventory found one GUI-linked guardian session solely for the
excluded reconciliation; no T-020-linked guardian source was found. Missing review
usage is N/A, not zero. Raw sessions, turn assignments and hashes remain private.

Standard API-equivalent prices checked 2026-10-25: per million uncached/cached/output
tokens, gpt-6.1-sol $2/$0.10/$10 and gpt-6-luna $0.10/$0.01/$0.50, from
[official OpenAI API pricing](https://developers.openai.com/api/docs/pricing).
All measured requests were below 272K input (maximum 105,123); short-context rates
apply. Cached input is a subset; reasoning is already included in Output. No
nonzero cache-write counter was observed; service-tier adjustments are not inferred.
Both measured models are priced. This is partial known API-equivalent cost,
not subscription spending or an invoice.
