# GUI handoff plans and CLI progress

T-007 / [issue #25](https://github.com/mhaduk/ck3-dynasty-map/issues/25) is complete after independent GUI review on 2026-10-23. All 36 handoff tests pass. The issue originally used T-003, already assigned to the Wiki task; historical records remain intact.

As the final preparation step, the coordinator supplies 1–20 major milestones after settling scope, permissions, outputs and checks. Use logical stages such as preparation, validation, review and final handoff. Include cleanup or publication only when required and authorized. The plan grants no additional permission.

Freeze one JSON plan through `handoff.py create --execution-plan` or a single fenced JSON object in the task description:

```json
{"execution_plan":{"total_steps":3,"steps":[{"id":"prepare","label":"Prepare bounded change"},{"id":"verify","label":"Validate and review change"},{"id":"handoff","label":"Finalize evidence and handoff"}]}}
```

The `--execution-plan` argument takes the inner object containing `total_steps` and `steps`. IDs must be unique lowercase identifiers; labels must be readable single lines. The helper validates the plan before READY. Existing planless handoffs remain compatible; CLI must not invent a plan for them.

CLI uses the supplied IDs with `progress <ID> --owner <owner> --revision <N> --start <milestone>` and `--done <milestone>`. Concrete commands remain the worker's responsibility. Normal command output appears between compact bars:

```text
●  T-007 [███████████████░░░░░░░░░░░░░░░] ~50% — milestone boundary
```

Current and completed IDs persist across interruptions. One stage is current at a time. Repeated current starts or completed finishes at the current revision are silent no-ops; stale revisions are rejected. Keep the last percentage throughout long stages. There is no ETA, elapsed-time display, timer or fabricated within-stage progress.

The percentage is the maximum of the prior display and the completed-stage fraction, capped at 99 before completion. Only completion of every stage and the existing result/check/provenance gates permits 100%, labelled CLI complete with GUI review pending. GUI acceptance and parent completion remain separate.

For unexpected major work within the frozen scope, `progress --amend '<replacement plan JSON>' --reason '<justification>'` can adapt labels or append necessary stages. Retain existing IDs/order and the 20-stage cap. Original scope and plan remain frozen; status records each amendment. The display never decreases. Intent and necessity still require review; changed scope requires a new handoff.

Failure retains progress below 100. Restart uses the same owner and current revision. Explicit coordinator retry archives the prior attempt, clears current/completed IDs, and retains amendments and the displayed high-water mark; every stage must pass again. Completed or consumed tasks reject progress writes. Owner, revision, locks, safe paths, frozen inputs and publication permissions retain their existing safeguards.

See the [full workflow](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/CODEX_WORKFLOW.md#gui-execution-plan-and-cli-progress) and [accepted task record](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/T-007-handoff-progress.md). Offline coverage includes plan validation, amendments, restart, retry, concurrency, interrupted writes, early-completion rejection and a full temporary-root demonstration. T-007 accounting was corrected from 56 saved response records: 4,675,197 total tokens, including 4,400,128 cached input. Known-model Standard API-equivalent usage is about $1.24; automatic review is measured but unpriced. The cutoff is original completion (2026-10-23T11:52:07.855Z); later correction work is excluded. See the canonical record for per-model counters and pricing limits. No CK3 action or measured savings is claimed.

T-012 / [#33](https://github.com/mhaduk/ck3-dynasty-map/issues/33) updates presentation to the canonical 30-cell Unicode bar, readable parent task and green ANSI bullet on color-capable terminals; uncolored output uses the same glyph. Relay meaningful persisted transitions in standalone commentary without ANSI. All original milestone/lifecycle semantics remain unchanged. GUI independently verified 82 affected tests. Handoffs also show actual frozen step count beside the approximate time range; see [GUI context estimates](GUI-context) for calibration and limits.
