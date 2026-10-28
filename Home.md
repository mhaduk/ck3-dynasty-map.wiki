# Dynasty Map for Crusader Kings III

![Before and After: user-supplied framed CK3 map comparison](https://raw.githubusercontent.com/wiki/mhaduk/ck3-dynasty-map/images/before-and-after.png)

Dynasty Map adds three dynasty-focused map views to Crusader Kings III, complementing the game's native House-level map view. It groups cadet Houses through Dynasty identity.

**Status:** Development build; no public beta has been released. The bounded target tested is CK3 1.20.1.2 / Steam build 26046173. R-009 accepts a local observer-lifecycle checkpoint, while save/removal and remaining persistence gates are planned under [T-025 / #51](https://github.com/mhaduk/ck3-dynasty-map/issues/51). This does not establish beta safety or broad compatibility.

## Workflow checkpoint

T-026 completed a bounded AI-assisted workflow audit and accepted local handoff-preview and policy-deduplication changes. Partial finite-cutoff known-model estimate: $22.07391212; later effectiveness and savings remain unproven. See [Issue #52](https://github.com/mhaduk/ck3-dynasty-map/issues/52), [AI Cost](AI-Cost) and [AI-assisted Development](AI-assisted-Development).

## Three views

| View | Question it answers |
|---|---|
| [Dynasty Realms](Map-Views#dynasty-realms) | Where does the Dynasty rule independently or under other rulers? |
| [Dynasty Holdings](Map-Views#dynasty-holdings) | Which counties are held by Dynasty members, and which lie below them in the de-facto hierarchy? |
| [My Realm & Dynasty](Map-Views#my-realm--dynasty) | Which counties are in the player's realm subtree, and where is the wider Dynasty? |

The default entry is Dynasty Realms. Selecting another view recomputes and displays it. To recompute the selected view, click its active view button again. Leaving for a native map mode and re-entering returns to Dynasty Realms and recomputes it.

## Start here

- [Map Views](Map-Views) explains the three categories and how they differ.
- [Installation & Usage](Installation-and-Usage) describes the current development-state usage and release boundary.
- [Compatibility & Known Issues](Compatibility-and-Known-Issues) lists tested scope and open limitations.
- [Troubleshooting / FAQ](Troubleshooting-and-FAQ) offers supported guidance.
- [Releases](Releases) records public release status.
- [Source repository](https://github.com/mhaduk/ck3-dynasty-map) · [Issues](https://github.com/mhaduk/ck3-dynasty-map/issues)

Detailed classification is on Map Views. Technical design and evidence are grouped under [Technical documentation](How-It-Works) and [Development](AI-assisted-Development).
