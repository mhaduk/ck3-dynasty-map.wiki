# Canonical task registry

GitHub issue titles allocate task IDs. Register and verify the issue before
creating local task records/handoffs or starting Codex execution. Closed IDs
remain reserved. IDs increase per class, never filling gaps; body mentions and
GitHub issue numbers do not allocate task IDs.

T-007 / [#31](https://github.com/mhaduk/ck3-dynasty-map/issues/31) reconciles the
registry on 2026-10-25. Progress is **T-003 / #25**: its later T-007 rename
collided with #31 and has been corrected. The old Wiki task was never registered;
it is preserved as unnumbered history. Frozen progress receipts retain their
original T007 labels as historical aliases, never as registry-task executions.
Old Wiki and superseded F-002 READY handoffs are quarantined without rewriting
their evidence. No research decisions or CK3 behavior change.

Use `task_registry.py next T` to query, then authorized `reserve` to create and
read back an issue before a local task. A race/API failure permits no new local
registration. `sync`, `verify` and read-only `audit` maintain the saved mirror;
`handoff.py create` requires matching `--parent` and `--issue`. Ordinary already
registered execution validates offline. GitHub cannot atomically guarantee unique
titles; detected collisions require reconciliation before retrying.

88 focused tests pass (42 lifecycle/progress, 18 registry, 15 context, 13 review).
Changes remain local in the working checkout until separately authorized Git
publication. This Wiki and the issue contain the reviewable result; the existing
published repository implementation does not acquire the guard until publication.

## Inventory

| Task | GitHub | State at audit | Local mirror |
|---|---|---|---|
| F-001 | [#20](https://github.com/mhaduk/ck3-dynasty-map/issues/20) | CLOSED | F-001-resume.md, F-001-dynasty-map-ux.md |
| F-002 | [#21](https://github.com/mhaduk/ck3-dynasty-map/issues/21) | CLOSED | F-002-dynasty-color-strategy.md |
| F-003 | [#22](https://github.com/mhaduk/ck3-dynasty-map/issues/22) | OPEN | F-003-dynasty-subview-definitions.md |
| F-004 | [#29](https://github.com/mhaduk/ck3-dynasty-map/issues/29) | CLOSED | F-004-diagnostics-hardening.md, F-004-icon-preparation.md |
| F-005 | [#30](https://github.com/mhaduk/ck3-dynasty-map/issues/30) | OPEN | F-005-functional-followups.md |
| F-006 | [#39](https://github.com/mhaduk/ck3-dynasty-map/issues/39) | OPEN | F-006-diagnostic-timer.md |
| R-001 | [#1](https://github.com/mhaduk/ck3-dynasty-map/issues/1) | CLOSED | R-001-environment-baseline.md |
| R-002 | [#2](https://github.com/mhaduk/ck3-dynasty-map/issues/2) | CLOSED | R-002-map-mode-definitions.md |
| R-003 | [#3](https://github.com/mhaduk/ck3-dynasty-map/issues/3) | CLOSED | R-003-map-mode-gui-inspection.md |
| R-004 | [#4](https://github.com/mhaduk/ck3-dynasty-map/issues/4) | CLOSED | R-004-generated-api-docs.md |
| R-005 | [#5](https://github.com/mhaduk/ck3-dynasty-map/issues/5) | OPEN | R-005-player-context.md |
| R-006 | [#6](https://github.com/mhaduk/ck3-dynasty-map/issues/6) | CLOSED | R-006-scope-links.md |
| R-007 | [#7](https://github.com/mhaduk/ck3-dynasty-map/issues/7) | CLOSED | Verified registry entry; issue owns specification |
| R-008 | [#8](https://github.com/mhaduk/ck3-dynasty-map/issues/8) | CLOSED | Verified registry entry; issue owns specification |
| R-009 | [#9](https://github.com/mhaduk/ck3-dynasty-map/issues/9) | OPEN / local checkpoint accepted; final closeout publication pending | R-009-barony-color-safety.md |
| T-025 | [#51](https://github.com/mhaduk/ck3-dynasty-map/issues/51) | OPEN / PLANNED, not started | T-025-lifecycle-persistence-followup.md |
| T-026 | [#52](https://github.com/mhaduk/ck3-dynasty-map/issues/52) | CLOSED / completed | T-026-astra-workflow-audit.md; partial cost, deferred audit remainder and effectiveness limits documented |
| R-010 | [#10](https://github.com/mhaduk/ck3-dynasty-map/issues/10) | CLOSED | Verified registry entry; issue owns specification |
| R-011 | [#11](https://github.com/mhaduk/ck3-dynasty-map/issues/11) | CLOSED | Verified registry entry; issue owns specification |
| R-012 | [#12](https://github.com/mhaduk/ck3-dynasty-map/issues/12) | CLOSED | Verified registry entry; issue owns specification |
| R-013 | [#13](https://github.com/mhaduk/ck3-dynasty-map/issues/13) | CLOSED | Verified registry entry; issue owns specification |
| R-014 | [#14](https://github.com/mhaduk/ck3-dynasty-map/issues/14) | CLOSED | R-014-source-map.md |
| R-015 | [#15](https://github.com/mhaduk/ck3-dynasty-map/issues/15) | CLOSED | R-015-clerical-regions.md |
| R-016 | [#16](https://github.com/mhaduk/ck3-dynasty-map/issues/16) | CLOSED | R-016-my-dynasty-pipeline.md |
| R-017 | [#19](https://github.com/mhaduk/ck3-dynasty-map/issues/19) | CLOSED | R-017-test-scenario-selection.md |
| R-018 | [#38](https://github.com/mhaduk/ck3-dynasty-map/issues/38) | OPEN | R-018-diagnostic-timing-research.md |
| T-001 | [#23](https://github.com/mhaduk/ck3-dynasty-map/issues/23) | CLOSED | T-001-agent-workflow-optimization.md |
| T-002 | [#24](https://github.com/mhaduk/ck3-dynasty-map/issues/24) | CLOSED | T-002-task-ai-cost.md |
| T-003 | [#25](https://github.com/mhaduk/ck3-dynasty-map/issues/25) | CLOSED | T-003-handoff-progress.md |
| T-004 | [#26](https://github.com/mhaduk/ck3-dynasty-map/issues/26) | CLOSED | T-004-issue-title-convention.md |
| T-005 | [#27](https://github.com/mhaduk/ck3-dynasty-map/issues/27) | CLOSED | T-005-research-backlog-review.md |
| T-006 | [#28](https://github.com/mhaduk/ck3-dynasty-map/issues/28) | CLOSED | T-006-workflow-automation.md |
| T-007 | [#31](https://github.com/mhaduk/ck3-dynasty-map/issues/31) | OPEN at audit cutoff | Verified registry entry; issue owns specification |
| T-008 | [#32](https://github.com/mhaduk/ck3-dynasty-map/issues/32) | CLOSED | T-008-workflow-optimization.md |
| T-009 | [#35](https://github.com/mhaduk/ck3-dynasty-map/issues/35) | CLOSED | T-009-structured-preflight.md |
| T-010 | [#36](https://github.com/mhaduk/ck3-dynasty-map/issues/36) | CLOSED | T-010-checkpoint-comparison.md |
| T-011 | [#37](https://github.com/mhaduk/ck3-dynasty-map/issues/37) | OPEN | T-011-deferred-workflow-optimizations.md |
| T-012 | [#33](https://github.com/mhaduk/ck3-dynasty-map/issues/33) | CLOSED | T-012-gui-context-measurement.md |
| T-013 | [#34](https://github.com/mhaduk/ck3-dynasty-map/issues/34) | CLOSED | T-013-wiki-cost-table.md |
| T-014 | [#40](https://github.com/mhaduk/ck3-dynasty-map/issues/40) | OPEN | Verified registry entry; issue owns specification |
| T-015 | [#41](https://github.com/mhaduk/ck3-dynasty-map/issues/41) | CLOSED | T-015-diagnostic-escalation.md |
| T-016 | [#42](https://github.com/mhaduk/ck3-dynasty-map/issues/42) | OPEN | Verified registry entry; issue owns specification |
| T-017 | [#43](https://github.com/mhaduk/ck3-dynasty-map/issues/43) | OPEN | Verified registry entry; issue owns specification |
| T-018 | [#44](https://github.com/mhaduk/ck3-dynasty-map/issues/44) | OPEN | Verified registry entry; issue owns specification |
| T-019 | [#45](https://github.com/mhaduk/ck3-dynasty-map/issues/45) | OPEN | Verified registry entry; issue owns specification |
| T-020 | [#46](https://github.com/mhaduk/ck3-dynasty-map/issues/46) | CLOSED | T-020-handoff-execution-plan.md |
| T-021 | [#47](https://github.com/mhaduk/ck3-dynasty-map/issues/47) | CLOSED | T-021-execution-review.md |
| T-022 | [#48](https://github.com/mhaduk/ck3-dynasty-map/issues/48) | OPEN | Verified registry entry; issue owns specification |

All other states are the verified audit snapshot. The Home cost summary now also includes the already accepted T-021 account that its earlier snapshot omitted. Original per-task counters are unchanged. Known unrounded grouped cost after these two additions is $94.71390072; N/A contributes zero only to cost arithmetic.

## AI costs

| Model | Input | Cached input (subset) | Uncached input | Output | Total tokens | Known-model API-equivalent cost |
|---|---:|---:|---:|---:|---:|---:|
| gpt-6.1-sol | 3396027 | 3297792 | 98235 | 19662 | 3415689 | $0.72286920 |
| **Total** | 3396027 | 3297792 | 98235 | 19662 | 3415689 | $0.72286920 |

Partial finite-cutoff coverage: 36 deduplicated response records from one saved
GUI session; no CLI session used. Existing accounting helper and independent
response-ID summation agree exactly. Frozen cutoff: 2026-10-25T08:07:33.096Z
(09:07:33 Warsaw). Later reporting, accounting and publication work is excluded.
Twelve same-day saved-session metadata files were checked; no linked automatic
review session/counters were found. Missing review usage is unavailable, not
zero. Source snapshot/hash, exact turn mapping and audit remain private.
No GUI context history was measured; no fabricated history link is added.

[Official Sol pricing](https://developers.openai.com/api/docs/models/gpt-6.1-sol)
checked 2026-10-25: Standard API-equivalent rates per million uncached/cached/output
tokens are $2/$0.10/$10. Maximum observed request input is 137,422, below the
272K long-context threshold. All recorded models are priced. Cached input is
a subset; reasoning output is already included in Output. No nonzero cache-write
counter was observed. Processing tier, tool fees and regional adjustments are
not inferred. This is a rough estimate for measured usage, not subscription
spend or an invoice. Historical cost amounts remain unchanged.
