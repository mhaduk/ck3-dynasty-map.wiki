# Diagnostic escalation and independent review

Escalation is optional for unresolved work with competing hypotheses,
contradictory evidence, weakly documented behavior, an expensive next
experiment, repeated rediscovery, or a material decision that benefits from a
fresh assumption challenge. It is not required for ordinary reproducible bugs,
a likely decisive check, mechanical work, missing user evidence, or token count
alone.

The Coordinator builds an immutable packet from named, bounded inputs and
manually sends the same packet and prompt to each chosen reviewer. The reviewer
is read-only and advisory; the Coordinator validates evidence, rejects repeated
experiments, preserves uncertainty, and owns synthesis and acceptance. Imported
responses remain separate untrusted text. External usage not exposed by the
service is unavailable, not zero; savings require later measurement.

```mermaid
flowchart LR
  C[Coordinator] --> P[Named immutable packet]
  P --> R[Manual advisory review]
  R --> S[Coordinator validation and synthesis]
  S --> A[Smallest next action]
```

## Packet and import safety

Each review ID names its output directory. The helper checks manifest and
identity types before using them and rejects a mismatch between the manifest,
identity and directory IDs. A genuinely absent optional source is recorded as
`UNAVAILABLE`; unsafe optional paths and symlinks, including dangling links,
fail closed. Reviewer files are created exclusively, and excerpts/replies use
Markdown fences that cannot be closed by literal fences in their text.

Packets and responses stay in ignored `.codex-sync/diagnostics/`. Do not include
private paths, credentials, raw logs, full conversations or unrelated user data
in public documentation. Inspect packet contents before transfer; automated
checks do not prove privacy.

## Manual handoff and return

The packet records identity/cutoff, build and revision/hash provenance, expected
and actual behavior, the unresolved decision, minimum architecture, evidence
classes, completed experiments with limits, open/weakened hypotheses, known
contradictions and non-repeat constraints. Named excerpts retain selectors and
hashes; UNKNOWN/INCOMPLETE statuses remain unchanged.

Preview, build and validate the packet using the repository's
[diagnostic review guide](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/DIAGNOSTIC_REVIEW.md).
The user supplies PACKET.md and REVIEW_PROMPT.md to a separate chat, then returns
the response by paste or an explicit file. Import it as advisory text. Coordinator
checks the actual question, constraints and target-build claims, rejects duplicate
experiments and selects one smallest useful experiment, source check, justified
fix or explicit unresolved/stop decision. No reviewer can accept a project task.

Keep a manual note of packet size, completed/recommended experiment counts,
whether review prevented duplication or changed direction, and model/surface
only when known. No API integration or new CK3 experiment is required.
