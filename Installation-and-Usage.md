# Installation & Usage

## Availability

Dynasty Map is in development and has no public Steam Workshop release. There is no supported public installation package or end-user installation procedure at this time. Do not treat repository research or probe files as an installable release.

## Current tested interaction

In the bounded development build, the Dynasty map entry opens Dynasty Realms by default. The three child views are Dynasty Realms, Dynasty Holdings and My Realm & Dynasty. Selecting a child view recomputes it from current player and Dynasty context. To recompute without changing views, click the active child-view button again. Leaving for a native map mode and re-entering opens at Dynasty Realms and recomputes that view. Invalid player or Dynasty context is intended to be unavailable, not neutral. These observations do not establish public-release readiness.

When a public release exists, installation steps will be added from the verified distribution path.

## Local development identity

Local development uses **Dynasty Map [DEV]** (`dynasty_map_dev` and the matching
local `.mod` wrapper). The former Native Menu, R005, R009 and R016 installed
probe entries have been removed; historical research sources remain preserved.
Enable DEV alone in the existing development playset.

The production name **Dynasty Map** is reserved for the reviewed package owned
by [T-014 / #40](https://github.com/mhaduk/ck3-dynasty-map/issues/40); its creation
is deferred, and no production placeholder is installed. Later production smoke
tests must disable DEV. This cleanup does not establish release or save safety.
See the [local preparation guide](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/LOCAL_MOD_VARIANTS.md)
and [T-019 completion](https://github.com/mhaduk/ck3-dynasty-map/issues/45).
