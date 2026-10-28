# Model routing and delegation

The GUI coordinator (Sol) owns task scope, acceptance criteria, architecture, material trade-offs, project direction, final review and the next step. The CLI worker (Luna) defaults to bounded COLLECT, VERIFY, RESEARCH and explicitly approved EXECUTE work. DECIDE remains with GUI.

CLI may interpret evidence and recommend options. It should complete useful, safe work within its frozen scope, then return material scope, architecture, direction, trade-off, consequential evidence conflict or permission questions to GUI. Results should carry compact provenance and preserve unknowns and upstream verdicts. GUI reviews decisive evidence and the scoped diff, widening review when risk, drift or missing provenance warrants it.

Model and reasoning profiles are recommendations unless the runtime confirms them. This routing contract does not implement a model switch or claim measured quality or cost savings. Existing handoff ownership, revision, lifecycle, compatibility and result checks remain in force. Legacy handoffs continue under their existing rules.

T-006 / [issue #28](https://github.com/mhaduk/ck3-dynasty-map/issues/28) records the accepted routing contract and its limits. [T-008 / issue #32](https://github.com/mhaduk/ck3-dynasty-map/issues/32) is planned for a new-session evidence review; its candidate improvements are not approved implementation work.


## T-026 audit disposition

The bounded audit found Sol/Medium sufficient for routine GUI coordination on available evidence, but not proven universally sufficient. It retained existing classification and independent-review boundaries and did not establish a causal model ranking or savings. Mechanical closeout should be routed by its own reasoning needs, not inherited from a prior high-complexity task. See [T-026 / #52](https://github.com/mhaduk/ck3-dynasty-map/issues/52).

## Independent review for substantial implementation

T-023 adds a shared review path for new substantial implementation work. GUI normally prepares a persistent Luna executor and a fresh read-only reviewer before the task is READY, and freezes the profiles and correction policy per task. Model and reasoning fields remain recommendations unless runtime metadata confirms them. The current T-023 review used the GUI-selected Sol 6.1 / High profile; that choice does not set a universal default.

The executor corrects bounded defects inside scope. The fresh reviewer decides whether findings are resolved. `ACCEPTED` and `ESCALATE TO GUI` stop the loop immediately; the finite policy stops when its selected correction limit is exhausted. Scope, architecture, permission and material trade-off decisions return to GUI. See [Independent implementation review](Implementation-review).
