# Workflow tools

These accepted tools provide bounded evidence for developer workflows. Their reports preserve source uncertainty and do not establish CK3 runtime compatibility.

- [T-008 offline evidence inventory](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/EVIDENCE_REPORT.md): explicit manifests, integrity pins, allowlisted projections and declared equality links.
- [T-009 structured preflight evidence](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/EVIDENCE_REPORT.md#structured-preflight): opt-in versioned JSON with legacy parity; no syntax/API/runtime proof.
- [T-010 finite checkpoint comparison](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/CHECKPOINT_COMPARISON.md): finite private metadata comparison; generation and continuity remain unknown and causality unproven.
- [T-012 GUI context measurement](GUI-context): local saved-text heuristic, aggregate prospective history, history links below cost tables, simple time calibration and consistent progress presentation; no session-management decisions.
- [T-011 deferred workflow ideas](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/T-011-deferred-workflow-optimizations.md) / [#37](https://github.com/mhaduk/ck3-dynasty-map/issues/37): remaining candidates and reopen criteria; no implementation is selected.

AI-cost amounts are rough API-equivalent estimates for measured usage, not subscription spending. Task-specific frozen cutoffs, missing counters and partial coverage remain in the canonical task records. Current official Standard prices were checked 2026-10-23 at [OpenAI API pricing](https://developers.openai.com/api/docs/pricing?latest-pricing-expanded=true); long-context Sol requests use per-request multipliers described there and in the [model documentation](https://developers.openai.com/api/docs/models/gpt-6.1-sol).


## T-026 workflow audit checkpoint

T-026 accepted a read-only `handoff.py preview` and current result scaffold, plus a read-only implementation-review projection. It also consolidated duplicated workflow policy into canonical procedures/references and retained the existing ownership, permission, stale-state and review boundaries. Both implementation stages received R1 ACCEPTED with zero corrections. First use was within T-026 itself, so independent effectiveness and savings remain unproven. See [Issue #52](https://github.com/mhaduk/ck3-dynasty-map/issues/52), the [canonical task record](https://github.com/mhaduk/ck3-dynasty-map/blob/codex/t-026-astra-workflow-audit/docs/tasks/T-026-astra-workflow-audit.md), and the [dated deferred snapshot](https://github.com/mhaduk/ck3-dynasty-map/blob/codex/t-026-astra-workflow-audit/docs/T026_DEFERRED_OPTIMIZATIONS.md).

## Independent implementation review (T-023)

Substantial implementation delegations normally use the accepted shared review loop. Before READY, GUI freezes paired execution/review contracts, profiles, acceptance evidence and a per-task correction policy: `MAX_CYCLES` with a positive selected limit, or `UNTIL_ACCEPTED_OR_ESCALATED` with no numeric limit. Three is a common proposal, not a fixed rule. Trivial work and legacy handoffs retain explicit exceptions.

The executor persists through corrections; every review uses a fresh read-only reviewer. Use the registered delegation ID with `wykonaj <delegation ID>`, `sprawdź <delegation ID>`, `popraw <delegation ID> <review ID>` and `gotowe <delegation ID>`. `ACCEPTED` returns the result to GUI for final acceptance. `ESCALATE TO GUI` stops immediately; with `MAX_CYCLES`, exhaustion stops after the final review. GUI keeps scope, permission and architecture decisions.

The ordinary ten-row handoff renderer must be called with the repository root so it resolves the registered delegation and validates the frozen paired contract before rendering. See the [implementation review contract](Implementation-review) and the [T-023 source record](https://github.com/mhaduk/ck3-dynasty-map/blob/ca6184ccf110d8a90e1ba4932364863df2388a04/docs/IMPLEMENTATION_REVIEW.md).
