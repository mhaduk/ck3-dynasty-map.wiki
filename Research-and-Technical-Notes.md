# Research & Technical Notes

This page indexes canonical records; it does not reproduce the full research ledger.

- **Product semantics:** [F-003](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/F-003-dynasty-subview-definitions.md), [ADR-010](https://github.com/mhaduk/ck3-dynasty-map/blob/main/docs/DECISIONS.md#adr-010--three-dynasty-views-and-their-native-map-layout).
- **Menu and bounded visual contract:** [F-001](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/F-001-dynasty-map-ux.md), [Map Rendering](Map-Rendering).
- **Palette strategy:** [F-002](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/F-002-dynasty-color-strategy.md).
- **Diagnostics:** [F-004](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/F004_DIAGNOSTICS.md), [diagnostic review](Diagnostic-review).
- **Player context and color-state safety:** [R-005](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/R-005-player-context.md), [R-009](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/R-009-barony-color-safety.md).
- **Compatibility and release gates:** [compatibility policy](https://github.com/mhaduk/ck3-dynasty-map/blob/main/docs/COMPATIBILITY.md), [versioning](https://github.com/mhaduk/ck3-dynasty-map/blob/main/docs/VERSIONING.md).
- **Architecture and decisions:** [ARCHITECTURE.md](https://github.com/mhaduk/ck3-dynasty-map/blob/main/docs/ARCHITECTURE.md), [DECISIONS.md](https://github.com/mhaduk/ck3-dynasty-map/blob/main/docs/DECISIONS.md).

The repository and linked issues own detailed evidence and chronology. The Wiki reports concise outcomes and limitations.


## R-009 local checkpoint (2026-10-27)

The corrected current-DEV fallback passed the bounded observer path: automatic
return to native Realms, native Cultures selection, return without automatic
Dynasty reentry, then ordinary manual reentry. The final saved title identity/RGB
map matched the corrected pre-observer checkpoint for 18,190 records. This is
not all-world-state equality or beta safety. T-025 / #51 remains PLANNED for the
unexplained 81-barony repeat discrepancy, corrected-candidate save/reload and
DEV-absent checks, and complete saved-title invariants. See the [R-009 record](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/R-009-barony-color-safety.md)
and [T-025 record](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/T-025-lifecycle-persistence-followup.md).
