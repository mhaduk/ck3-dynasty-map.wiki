# AI-assisted Development

The project uses AI tools within a user-led workflow. The user and GUI coordinator own scope, acceptance, architecture, material trade-offs and final decisions. Bounded CLI work follows explicit permissions and returns evidence or a result for independent review where configured. AI does not own the project or publish changes autonomously.

```text
User
  -> GUI coordinator: scope, criteria and decisions
  -> bounded CLI handoff(s)
  -> evidence / implementation result
  -> coordinator review and decision
  -> repository or GitHub state, when separately authorized
```

- [Model Routing](Model-routing) describes task ownership and routing.
- [Handoff Progress](Handoff-progress) documents frozen milestones and progress.
- [Independent implementation review](Implementation-review) documents the accepted review loop.
- [Workflow tools](Workflow-tools) indexes accepted bounded tools.
- [Diagnostic review](Diagnostic-review) is an optional accepted review method for selected uncertain technical questions; it is not a required product workflow.
- [Historical task accounting](AI-Cost) contains the historical measured accounting.

T-026 / [Issue #52](https://github.com/mhaduk/ck3-dynasty-map/issues/52) records accepted local handoff-preview and policy-consolidation changes. The first use is an initial observation only; independent real-task effectiveness and savings are unproven. See the [deferred audit remainder](https://github.com/mhaduk/ck3-dynasty-map/blob/codex/t-026-astra-workflow-audit/docs/T026_DEFERRED_OPTIMIZATIONS.md).

No token or cost savings claim is made.
