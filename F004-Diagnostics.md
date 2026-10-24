# F-004 diagnostics and modifier interactions

This page records a bounded result on CK3 1.20.1.2 / Steam build 26046173 in
the fresh paused Ismail 867 fixture. It is not a release-wide compatibility,
clean-log or lifecycle guarantee.

## Reading the diagnostic result

The current DIAG V3 summary and sample callbacks use named values from CK3's
native `debug_log_scopes = yes` output. Earlier localized numeric summaries
printed zero even when the saved snapshot values were positive. Current
diagnostics do not rely on those localized numbers; their underlying evaluation
mismatch is not claimed as fixed. Native debug output is build-bound diagnostic
evidence, not a stable serialization API.

DIAG V3 supplies twelve named counters and bounded samples: up to ten entries
per role and twenty detail records. AUDIT V4 separately checks a complete
selected-view frame against the emitted roster and actor declarations. Keep
operation framing, file-interval completeness, count agreement, role/RGB
agreement and user acceptance as separate verdicts. A sample operation may be
fully framed while its containing file remains INCOMPLETE at a partial
boundary. An AUDIT V4 PASS applies to one named view and its emitted roster;
the three views require separate captures.

Accepted isolated audit results:

| View | Result | Primary / Secondary / Neutral | Emitted counties/results | Actors | Role / intended RGB | Attempted writes |
|---|---|---|---:|---:|---|---:|
| REALMS | PASS | 31 / 3 / 4,669 | 4,703 | 1,854 | MATCH | 0 |
| HOLDINGS | PASS | 16 / 18 / 4,669 | 4,703 | 1,854 | MATCH | 0 |
| MY_REALM | PASS | 2 / 32 / 4,669 | 4,703 | 1,854 | MATCH | 0 |

The latest bounded sample operations returned 10/10/10 roles for HOLDINGS,
10/3/10 for REALMS and 2/10/10 for MY_REALM, each with twenty detail records.
They are examples, not a global classification audit.

## View buttons and modifiers

The three controls occupy a fixed 130×40 host. The normal and audit rows each
contain three 40×40 buttons with 5 px gaps at the same origin; the decorative
icons are 26×26. The user accepts the stationary layout and tested icon hits
when Shift+Option is held/released without clicking and then used normally.
This is a fixture/build observation, not proof of the engine's internal
layout or hit-test implementation.

| Action | Result |
|---|---|
| Ordinary click | Recompute and display the chosen view. |
| Shift+click | Emit compact DIAG V3 summary and display the view. |
| Option+click | Emit DIAG V3 bounded samples and display the view. |
| Shift+Option+click | Run read-only AUDIT V4 for only the chosen view. Top-level Dynasty uses REALMS. |

The approved hover text names the view and explains its legend in plain
language. Troubleshooting gestures are documented here; public tooltips do not
expose diagnostic hints.

## Limits

Earlier failed and truncated captures remain part of the history. The latest
sample file interval remains INCOMPLETE at its partial boundary. Initialization
and court-scene errors remain unattributed; no clean-log or harmlessness claim
is made. No independent global census, stored-RGB getter, pixel comparison,
save/removal check or lifecycle-safety result follows. A map-mode change or
definition reset is not proof that original RGB values were restored. See the
[F-001 map-painting guide](F001-Map-Painting) for the delivered menu and visual
scope; residual functional/artwork work, context handling and exact RGB/save/
removal ownership stay with their existing tasks.
