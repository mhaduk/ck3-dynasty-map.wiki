# Model routing and delegation

The GUI coordinator (Sol) owns task scope, acceptance criteria, architecture, material trade-offs, project direction, final review and the next step. The CLI worker (Luna) defaults to bounded COLLECT, VERIFY, RESEARCH and explicitly approved EXECUTE work. DECIDE remains with GUI.

CLI may interpret evidence and recommend options. It should complete useful, safe work within its frozen scope, then return material scope, architecture, direction, trade-off, consequential evidence conflict or permission questions to GUI. Results should carry compact provenance and preserve unknowns and upstream verdicts. GUI reviews decisive evidence and the scoped diff, widening review when risk, drift or missing provenance warrants it.

Model and reasoning profiles are recommendations unless the runtime confirms them. This routing contract does not implement a model switch or claim measured quality or cost savings. Existing handoff ownership, revision, lifecycle, compatibility and result checks remain in force. Legacy handoffs continue under their existing rules.

T-006 / [issue #28](https://github.com/mhaduk/ck3-dynasty-map/issues/28) records the accepted routing contract and its limits. [T-008 / issue #32](https://github.com/mhaduk/ck3-dynasty-map/issues/32) is planned for a new-session evidence review; its candidate improvements are not approved implementation work.
