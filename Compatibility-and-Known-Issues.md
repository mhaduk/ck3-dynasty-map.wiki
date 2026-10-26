# Compatibility & Known Issues

## Verified scope

The current bounded target is Crusader Kings III 1.20.1.2 / Steam build 26046173. The evidence covers selected fresh-session fixtures and is not broad compatibility acceptance. No public beta is available.

## Known limitations and unverified cases

- **Unverified:** other CK3 versions, total conversions, multiplayer and achievement/Ironman compatibility.
- **Unverified:** UI/map-mode overhaul interactions beyond the tested fixture. Mods that replace map-mode definitions or their GUI are likely conflict points; no universal compatibility result is established.
- **Known limitation:** exact restoration and isolation of shared map-color state, save/load behavior and safe removal are unresolved. Do not infer restoration from returning to a native view.
- **Unverified:** full invalid-player/no-Dynasty context and context-loss behavior. The semantic contract treats invalid context as unavailable, not neutral.
- **Unverified:** complete global coverage, exact stored RGB readback, all rendered pixels and broad performance. A bounded same-save timing near two seconds did not establish a speedup.
- **Observed issue with bounded scope:** two duplicate-title errors persisted in one old session; their cause and impact remain unknown. A separate fresh-game comparison did not reproduce them, which does not establish a general fix.

The tested build is a target, not a support declaration. See the [canonical compatibility policy](https://github.com/mhaduk/ck3-dynasty-map/blob/main/docs/COMPATIBILITY.md), [F-005](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/F-005-functional-followups.md), [R-005](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/R-005-player-context.md) and [R-009](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/R-009-barony-color-safety.md).
