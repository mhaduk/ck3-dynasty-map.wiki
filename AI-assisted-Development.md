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

No token or cost savings claim is made.
