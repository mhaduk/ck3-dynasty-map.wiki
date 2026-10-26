# Map Rendering

## Current bounded path

The three selected views use CK3's native baronies renderer. Each operation validates fresh player/Dynasty context, classifies counties according to [F-003](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/F-003-dynasty-subview-definitions.md), and projects each county role to its constituent baronies. The same shared title-color data feeds the native renderer; the views do not use separate textures or isolated per-view color storage.

The accepted presentation uses native-style gradient profiles in the three custom mode definitions. This corrected bounded appearance in the tested fixture; it does not establish behavior at every zoom or with other mods. The selected view recomputes before display. Selecting another view recomputes that view; clicking the active view button again recomputes it in place.

The accepted F-001 user interaction and bounded evidence are summarized in the [repository rendering guide](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/F001_MAP_PAINTING.md). A completed emitted batch covered 4,703 counties per view, but emitted data is not a global census, stored-RGB readback or pixel proof.

## Limits

The renderer writes shared mutable title RGB. Automatic restoration on native-map return, context loss, save/load or mod removal is not established. A map switch does not prove that prior values were restored. Exact RGB readback and full rendered-pixel coverage remain open under [R-009](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/R-009-barony-color-safety.md); context safety remains open under [R-005](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/R-005-player-context.md).
