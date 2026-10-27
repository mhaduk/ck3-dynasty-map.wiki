# Compatibility & Known Issues

## Verified scope

The current bounded target is Crusader Kings III 1.20.1.2 / Steam build 26046173. The evidence covers selected fresh-session fixtures and is not broad compatibility acceptance. No public beta is available.

## Known limitations and unverified cases

- **Unverified:** other CK3 versions, total conversions, multiplayer and achievement/Ironman compatibility.
- **Unverified:** UI/map-mode overhaul interactions beyond the tested fixture. Mods that replace map-mode definitions or their GUI are likely conflict points; no universal compatibility result is established.
- **Known limitation:** exact restoration and isolation of shared map-color state, corrected-candidate save/load and safe removal remain unresolved. The accepted observer path is bounded; do not infer restoration or harmless persistence from returning to a native view.
- **Bounded result:** on CK3 1.20.1.2 the corrected fallback returned observer mode from an active Dynasty view to native Realms; native Cultures remained selectable, and return to the original player required ordinary manual Dynasty entry. This does not close R-005 full invalid-player/no-Dynasty dispatch coverage.
- **Unverified:** complete global coverage, exact stored RGB readback, all rendered pixels and broad performance. A bounded same-save timing near two seconds did not establish a speedup.
- **Observed issue with bounded scope:** two duplicate-title errors persisted in one old session; their cause and impact remain unknown. A separate fresh-game comparison did not reproduce them, which does not establish a general fix.

The tested build is a target, not a support declaration. See the [canonical compatibility policy](https://github.com/mhaduk/ck3-dynasty-map/blob/main/docs/COMPATIBILITY.md), [F-005](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/F-005-functional-followups.md), [R-005](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/R-005-player-context.md) and [R-009](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/R-009-barony-color-safety.md).


The earlier 81-barony repeated-cycle mismatch remains unexplained. Corrected-candidate save/reload, a fresh-process DEV-absent load and complete saved-title invariants are planned under [T-025 / #51](https://github.com/mhaduk/ck3-dynasty-map/issues/51). R-009 local checkpoint acceptance is not SAFE FOR BETA.
