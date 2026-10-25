# Independent implementation review loop

T-023 accepted a shared, cooperative workflow for independent implementation review and bounded correction. It helps keep ordinary implementation defects in CLI while GUI retains task decisions and final acceptance. The guard validates local records; it cannot prove OS isolation, runtime freshness or actual model identity.

## Prepare and route

Before a review-enabled task is READY, GUI freezes paired execution and review contracts from the same task state: scope, acceptance criteria, permissions, evidence plan, selected profiles and correction policy. Choose `MAX_CYCLES` with a positive task-specific limit or `UNTIL_ACCEPTED_OR_ESCALATED` without a numeric maximum. Three is a normal proposal, never a semantic constant. Trivial or legacy handoffs can retain explicit exceptions.

The executor remains the same session where practical. Each reviewer is a fresh, read-only session. Model and reasoning profiles are recommendations unless runtime evidence confirms them. GUI owns architecture, scope, permissions, trade-offs and final acceptance.

## Commands and stopping rules

Use the registered delegation ID for all lifecycle commands:

```text
wykonaj <delegation ID>
sprawdź <delegation ID>
popraw <delegation ID> <review ID>
gotowe <delegation ID>
```

`CHANGES REQUIRED` creates a bounded correction package for the original executor. A fresh reviewer assesses the corrected result; executor claims alone do not resolve findings. `ACCEPTED` means ready for GUI receipt, not issue closure. `ESCALATE TO GUI` stops immediately under either policy. Under `MAX_CYCLES`, the loop stops when the final review exhausts the selected correction budget. An open-ended policy has no count-based stop.

## Registered handoff and evidence

The normal `handoff.render_handoff_table` entry point receives the repository root, resolves the registered delegation and parent from status, validates the exact frozen paired contract, and renders the ten-row handoff with `Plan of execution` last. Do not use the pure formatter as a substitute for this verification. Unknown runtime identity, session freshness or model profile stays unknown.

The reviewer inspects the frozen contract, current result, diff, tests and bounded evidence. T-021 execution observations still require explicit GUI triage; the live optimization inventory remains GUI-owned. See the [T-023 implementation contract](https://github.com/mhaduk/ck3-dynasty-map/blob/ca6184ccf110d8a90e1ba4932364863df2388a04/docs/IMPLEMENTATION_REVIEW.md), [workflow tools](Workflow-tools), and [model routing](Model-routing).

T-023 implementation is accepted locally. Issue [#49](https://github.com/mhaduk/ck3-dynasty-map/issues/49) remains open until GUI verifies the finite-cutoff saved-session accounting and completes the final Wiki cost rollup.

## T-024 routing guardrails

During existing GUI preparation, classify the current operation as MECHANICAL,
STANDARD, COMPLEX or DIAGNOSTIC and freeze its concise reason in the existing
contract. Mechanical execution may use Luna without independent review;
standard/complex review starts at Sol/Medium when useful. High needs a concrete
risk reason; XHigh/Max is never automatic. Diagnostics reuse T-015.
After current ACCEPTED, GUI normally checks the receipt only; substantive
inspection needs a concrete risk. Accepted-work closeout, approved installation
and deterministic bounded log checks do not inherit the previous reasoning tier.
Required validation and permissions remain unchanged. See the accepted
[T-024 record](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/T-024-execution-classification.md).
