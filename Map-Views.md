# Map Views

Crusader Kings III's native Houses view remains the House-level view. Dynasty Map adds a Dynasty perspective that includes cadet Houses through shared Dynasty identity. The images below are user-supplied illustrations; framing and captions do not independently verify gameplay semantics.

## Houses

![Native Houses view illustration](https://raw.githubusercontent.com/wiki/mhaduk/ck3-dynasty-map/images/houses.png)

Houses is the game's native House-level map view. Dynasty Map does not change its behavior.

## Dynasty Realms

![Dynasty Realms view illustration](https://raw.githubusercontent.com/wiki/mhaduk/ck3-dynasty-map/images/dynasty-realms.png)

This view answers where the player's Dynasty rules independently or appears within another ruler's de-facto chain. **Primary** (dark) applies when the highest ruler in the county holder's chain belongs to the player's Dynasty. **Secondary** (light) applies when the holder or a senior above them belongs to the Dynasty, but the highest ruler does not. **Neutral (grey)** applies when neither condition matches or the county is unheld.

**Example:** a foreign count beneath an independent Dynasty duke is Primary because that duke is the highest ruler. A Dynasty count beneath a foreign king is Secondary.

## Dynasty Holdings

![Dynasty Holdings view illustration](https://raw.githubusercontent.com/wiki/mhaduk/ck3-dynasty-map/images/dynasty-holdings.png)

This view answers which counties are held by Dynasty members and which are held beneath a Dynasty member in the de-facto liege chain. **Primary** (dark) means the county holder belongs to the player's Dynasty. **Secondary** (light) means at least one senior above the holder belongs to it, when the holder is not already a match. **Neutral (grey)** means neither condition matches or the county is unheld.

**Example:** A county held by a Dynasty count beneath a foreign king is Primary. A foreign county held by a count beneath a Dynasty duke (not the player) is Secondary.

## My Realm & Dynasty

![My Realm & Dynasty view illustration](https://raw.githubusercontent.com/wiki/mhaduk/ck3-dynasty-map/images/my-realm-and-dynasty.png)

This view separates the player's own de-facto realm subtree from the wider Dynasty. **Primary** (dark) applies when the player holds the county or is among its de-facto seniors. **Secondary** (light) applies to a county outside that subtree when its holder or a senior belongs to the player's Dynasty. **Neutral (grey)** means neither condition matches or the county is unheld.

**Example:** a foreign count held by a vassal of the player is Primary. A county held by an independent Dynasty relative outside the player's subtree is Secondary. Sibling vassals under the same ruler are outside the player's subtree.

## Shared rules

Classification uses counties. A county's role is projected to its constituent baronies, regardless of each baron's Dynasty. Cadet Houses match through Dynasty identity; senior checks still apply if the holder has no Dynasty. Only ordinary de-facto liege relationships classify a county. De-jure claims, occupation, and tributary or suzerain relationships do not.

Evaluate Primary before Secondary: if both conditions match, the county receives Primary. An invalid player or Dynasty context makes the views unavailable; it is not an all-neutral result. The role names describe semantics. Actual color rendering, restoration, save/load and removal safety have separate limitations in [Compatibility & Known Issues](Compatibility-and-Known-Issues).

Canonical semantics: [F-003](https://github.com/mhaduk/ck3-dynasty-map/blob/research/native-menu-alternative/docs/tasks/F-003-dynasty-subview-definitions.md), [ADR-010](https://github.com/mhaduk/ck3-dynasty-map/blob/main/docs/DECISIONS.md#adr-010--three-dynasty-views-and-their-native-map-layout), [issue #22](https://github.com/mhaduk/ck3-dynasty-map/issues/22).


## Observer and native map behavior

On the tested CK3 1.20.1.2 development path, losing the player context while a
Dynasty view was active returned the observer to native Realms. The observer
could select native Cultures. Returning to the original player did not force a
Dynasty view; normal manual entry worked. This is a bounded tested behavior,
not a guarantee for every invalid-context path. The remaining persistence and
save/removal limits are listed in [Compatibility & Known Issues](Compatibility-and-Known-Issues)
and tracked by [T-025 / #51](https://github.com/mhaduk/ck3-dynasty-map/issues/51).
