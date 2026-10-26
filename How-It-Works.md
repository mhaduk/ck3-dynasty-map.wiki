# How It Works

Dynasty Map uses the current player and their Dynasty to classify counties, then projects each county result to its constituent baronies for the selected map view.

```text
current player + Dynasty
        -> county classification
        -> Primary / Secondary / Neutral role
        -> county-to-barony projection
        -> shared map-color input and CK3 rendering
        -> selected Dynasty view
```

The three views use Dynasty identity so cadet Houses are included. The semantic unit is the county. Classification follows ordinary de-facto senior chains; de-jure hierarchy is used only when projecting the result to baronies. Primary takes precedence over Secondary.

The current bounded implementation writes shared title RGB values and uses CK3's baronies renderer. The views do not have isolated color storage. Exact restoration, context loss, save/load and removal behavior remain unresolved. See [Map Rendering](Map-Rendering) and [Compatibility & Known Issues](Compatibility-and-Known-Issues).

Canonical ownership: [F-003](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/F-003-dynasty-subview-definitions.md) defines semantics; [F-001](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/F-001-dynasty-map-ux.md) owns menu and visual behavior; [F-002](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/F-002-dynasty-color-strategy.md) owns palette strategy; [architecture](https://github.com/mhaduk/ck3-dynasty-map/blob/main/docs/ARCHITECTURE.md) records technical design.
