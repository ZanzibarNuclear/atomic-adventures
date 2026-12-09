# Map extent expansion

| | |
| --- | --- |
| **Date** | 2026-12-09 |
| **Status** | Proposal. Not a contract, and not an implementation plan. |
| **Scope** | How a play instance loads the authored world for the part flags on the save. `part.i`, `part.ii`, and `part.iii` use the same rule. |

This document stands on its own. The story drafts beside it (`storyboard.md`, `part-ii-daily-operations.md`) describe a plot. This one does not. It uses those drafts only as evidence of what the game records today.

## Decisions

The phase of the game is a flag. Milestones stay what they already are: a record that something happened. They do not decide which map is loaded.

| Flag | Set when | What it loads | Cleared? |
| --- | --- | --- | --- |
| `part.i` | The slot is created. This is the start of Part I. | The outdoor map and the utility station as authored today. | Never, during a play. |
| `part.ii` | The first time station power comes on. The same success records milestone `hydro.online`. | Part II outdoor areas: the compound beyond the station, and the road past the north end. The elevator shaft, once it exists. | Never, during a play. |
| `part.iii`, and any part after it | When that part begins. This proposal does not choose those moments. | That part’s objects. The Part II design does not specify them. | Never, during a play. |

Every part is a flag. Part I is not the leftover world that loads when no flag is set. `part.i` is set when the slot is created, and it stays set when later flags are set. A play with only `part.i` is Part I. A play with `part.i` and `part.ii` is in daily operations. Each later flag adds that part’s objects and leaves the earlier flags set.

`part.ii` is not `hub.hydro_online`, which the connect-power action already sets, and it is not facility `hydro.online`, which can turn off again. `part.ii` means this play has entered daily operations: keeping the power on, and using the stove, the readers, and the e-buggy.

A running game only moves forward. Loading a save that has `part.i` and not `part.ii` is an earlier moment, not an undo. Within one play a part flag is not removed, so the areas it loaded are not taken away. A snapshot written before part flags existed has none of them. Loading that snapshot sets `part.i` once, because that play is already in Part I. After that write, the flags are explicit. New games set `part.i` themselves at creation.

The notable marks of the transition are the ones the player can use. The new land becomes available to travel, still hidden until entered. The same save slot keeps a snapshot of the moment each later part began, so Start over can return there.

## The rule

The world builder authors every part into the world documents. A play instance loads the objects whose part flag is set. `part.i` loads the starting outdoor map and the station. `part.ii` loads its areas on top of that. Each later part loads its own objects the same way.

Discovery is unchanged on a loaded map. A hex stays hidden until the player travels into it. Fog is still the one-step preview of an undiscovered neighbor of the current hex. Known-area travel still crosses only discovered hexes. Loading an area does not discover it, reveal it, or move the player.

A hex is discovered only after it has been loaded. A discovered hex is therefore not a locked hex. Ordinary play has no discovered-and-locked state. A Part I save has not loaded the Part II hexes, so it cannot list them as discovered. After `part.ii` is set, those hexes stay loaded for the rest of that play, and discoveries on them stay discoveries.

The e-buggy is not the gate. Once a hex is loaded, the travel rules already in the game decide whether the player walks or drives. The buggy is why the new land is practical to cross.

## What a play instance loads

Outdoor content stays one ordered document, `outdoor-main`, as [world authoring](../../contracts/world-authoring.md) requires. The utility station stays `utility-station`. A later part may add objects to those documents or add a map document of its own. This proposal specifies the Part II outdoor areas and leaves later maps unspecified.

The documents ship whole, including land the current part cannot meet. Production is a static export. The playable client decides what to load from the flags on the save. Holding later parts out of the export would freeze the smaller world for the life of that build.

Each authored outdoor object carries a part id:

| Object | Part field |
| --- | --- |
| Hex | `part.i`, `part.ii`, `part.iii`, or a later part. Required. |
| Opening, placement, stand | Follows its hex. |
| Fence, stream, route, and any other polyline | Its own part id, because its points already leave the grid. |
| Existing station rooms | `part.i`. |
| New station place the player meets in Part II (the elevator shaft, once it exists) | `part.ii`. |
| A later map, if a part adds one | That part’s flag. The whole map loads together. |

`fence-run-south` already runs past the southern hexes: a vertical line near x=84 from y=74 to y=−128, while the south point of an r=0 hex of size 44 sits near y=+44. `fence-run-west` runs along y=−128 through the gate. `compound-road` ends at `road-fork`. Those polylines are tagged `part.i` even where a point sticks into space a later hex will occupy. Clipping them by “which hex contains this point” would change the Part I map the day the later hex is authored. A continuation that should stay hidden is a separate object tagged `part.ii`.

Every object names a part. An object with no part id is loaded for no flag. An object whose flag is unset is not loaded. Adding a hex and leaving it unassigned hides it from every part, which is the safe accident. Tagging a Part II hex `part.i` is the leak: it loads at the start of the game. The builder shows the part on the object, the same way for `part.i` as for any later part, and it can filter to one part. The hexes, polylines, and station rooms that exist today are marked `part.i` when the field is introduced, so the current map does not go blank and new objects do not inherit that mark by omission.

The world builder shows every part. It can filter to one part, and dormant parts stay visually distinct for the author. The playable scene never receives the unloaded objects. Its hex list, feature list, route list, fog, travel, known-area planning, barrier search, and story `moveTo` all see the loaded set only. The development movement audit paints every hex in that display list as discovered (`OutdoorScene.vue`). Because the display list is the loaded set, the audit cannot show a dormant part as visited terrain.

The player’s save does not store a separate extent record. The part flags are the record. `discovered` and `discoveredOpenings` stay as they are, and they only name things the play had loaded.

## How a part opens

Creating a slot sets `part.i` and loads the objects tagged with it. That is the same step a later part uses: set the flag once, then load that part’s objects. The Part I map comes up undiscovered except for the hex the new game already stands on, which is the discovery rule the game has today.

When the first successful power-on happens:

1. Set `part.ii` if it is unset. Do this in the same success that records milestone `hydro.online`.
2. If this slot has no snapshot for `part.ii` yet, store one (below).
3. Reload the outdoor map from the documents using the flags now on the save. Part II hexes join as undiscovered ids.

The map document does not set the flag. The power-on success does. A missing or misspelled flag id leaves the extra land unloaded.

If the player is indoors, the outdoor picture does not change until they stand outside. The next time they stand beside a newly loaded hex, that hex is an undiscovered neighbor and the existing fog rule draws it. If they are already on a border hex, the fog appears as soon as the load finishes. The camera stays the fixed gameplay frame. Full-map mode still draws discovered hexes only.

Any later part is the same sequence: set that part’s flag once, store a snapshot for it if the slot does not have one, and load that part’s objects undiscovered. Setting a later flag does not clear earlier ones.

A part flag does not pull the player into the new area. Fog and steps still come from neighbors of the hex they occupy. Entrances that lead into a later part’s map can be found on the map that is already loaded. They have no destination until that later flag loads it. This document designs the Part II land. It does not design the maps after it.

## Discovery on a loaded map

Dormant land is absent, in the same way a hex that was never drawn is absent.

Today the played outdoor map is fourteen hexes, axial q from −2 to 3 and r from 0 to 3, and it is not a filled rectangle. Pixel y decreases as r increases, so increasing r is north. The southern edge is r=0: `utility-yard`, `south-pines`, `lower-stand`. The road north ends at `road-fork` (q=−1, r=3). `upper-gorge` is already on this map, west of the fork. There is no hex with r<0 and no hex north of r=3. The station document has fifteen rooms and no elevator, shaft, tunnel, or underground.

Fog (`evaluateMapViewport` in `game/src/lib/maps/composables/useHexMapViewport.js`) looks up the six axial neighbors of the current hex in the hex list it was given. A neighbor that was not loaded is not a fog tile. With only the fourteen hexes loaded, the southern edge shows no southern fog, and `road-fork` shows no fog further north. That is the Part I edge.

`canReachHex` in `useOutdoorMovement.js` refuses a hex missing from `hexById`. For a loaded undiscovered hex, it allows one adjacent step. Known-area planning (`planKnownHexPath`) returns no path unless both ends are discovered, and it walks only discovered neighbors. `markDiscovered` runs when `currentId` changes, and the save keeps the list.

Unloaded hexes are excluded before those functions run. They are not fog, not a step, not a known-area hop, not a route stub, and not a barrier the player can search. A story `moveTo` of an unloaded id fails the same way a move to an unknown id fails today.

When `part.ii` is set, the new hexes load as undiscovered. The player sees fog from a neighboring hex they already occupy, steps in, and that step records the discovery. Hexes farther in stay fully hidden until the player is next to them. Known-area travel crosses a new hex only after it has been entered. Because the flag is not removed, that discovery is never locked afterward.

Openings on a new hex stay out until the hex is loaded. After that, a hidden opening is still found by search, and an obvious one is still obvious. The Part I gate and the hole in `south-pines` are passages inside the current map. They are not the part gate.

## Start over

Restart today wipes one slot and starts a fresh story in it. Menu **Restart** confirms with “Saved progress will be erased,” then `beginFreshGame` in `GameView.vue` calls `clearSave`, `resetGameState`, and starts story mode. The failure panel’s **Restart Game** does the same wipe on the active slot, with no extra confirm. **New Game** is a different action: it fills an empty slot, or asks which of the three games to replace.

That wipe stays “start from the beginning.” It clears the slot’s current play and every part snapshot stored with it. The other two slots are untouched.

Once a slot has a snapshot for a later part, Restart and the failure restart offer one more choice for each such snapshot: return to the beginning of that part. The Part II choice is the first. Part III, Part IV, and any part after them are the same choice when their flags have been set. A slot that only has `part.i` still offers the beginning alone, which is what Restart does today.

Returning to a part loads that snapshot as the slot’s current play. The snapshot stays, so the same return can be used again. Snapshots for parts after the one chosen are dropped, because they belong to the play that was just left. Snapshots for earlier parts stay. The current play is replaced. It is not copied into another slot.

Each snapshot is a full player state at the moment that part’s flag was set, before travel in the new area: place, clock, holdings, flags (including the new part flag and every earlier one), milestones, and discoveries. For `part.ii` that moment is first power-on. The new hexes are loaded and undiscovered. The player is wherever the power came on, which today is the control room. `part.i` does not store a snapshot. Starting from the beginning already rebuilds that moment by wiping the slot.

The snapshot lives in the same `localStorage` record as the current game (`atomic-adventures:save:slot:N` in `useSaveGame.js`). The record gains a `partStarts` map keyed by part flag. The current play stays in the fields `captureSnapshot` already writes, so an old save that has no `partStarts` still loads, and its Restart is still only “start from the beginning.” Later saves of the slot update the current play and leave `partStarts` alone, except when Start over drops entries as above.

A part snapshot is another copy of player state: flags, story, clock, holdings, lessons, milestones, facilities, and which hexes and rooms have been discovered. It is not a copy of the world document. Three slots and a handful of part snapshots stay well under the usual per-origin `localStorage` limit (about 5 MB). This proposal stays on local storage. A write that fails because the origin is out of room is the signal to move saves off the device. Remote storage is the likely later home for the same slot record. It is not part of this design.

Loading another slot that has `part.i` and not `part.ii` is loading a Part I game. It does not clear flags or snapshots on a different slot.

## Worked example

**Part I, flag `part.i`.** Set when the slot is created. Hexes, each tagged `part.i`:

`utility-yard`, `south-pines`, `lower-stand`, `the-flats`, `west-slope`, `center-pines`, `east-pines`, `origin`, `lower-gorge`, `gate-woods`, `north-bend`, `far-pines`, `upper-gorge`, `road-fork`.

Polylines: `mountain-stream`, `fence-run-south`, `fence-run-west`, `compound-road`, `gorge-access-drive`, `station-driveway`.

Hex-keyed openings stay with their hexes: `compound-gate`, `upper-gorge-bridge`, `the-flats-ford`, `south-pines-hole`.

The station’s existing rooms are tagged `part.i` and load with this flag. The fence and the closed gate still block movement. The part rule does not replace those barriers.

**Part II, flag `part.ii`.** One flag, two outdoor regions, because both load together:

- Hexes south of the station, past the r=0 edge, on the side of the fence the south run already points into.
- Hexes the road continues into past `road-fork`. `upper-gorge` stays `part.i`.

Those hexes are not authored here. When they are, each new hex is tagged `part.ii`. A new stretch of fence or road is a new polyline tagged `part.ii`. The existing fence and road stay `part.i`.

Places the player can find only after `part.ii`, including an entrance that will later lead onward, are tagged `part.ii`. The map they would enter is a later part. This document does not design that map. The entrance has nowhere to go until that later flag loads it.

Until `part.ii` is on the save, a player on `utility-yard` or `road-fork` gets the edge they get today: fewer than six neighbors, no fog where the new land will be, no step off the map.

After the flag, a player on that edge sees fog on the new neighbors and can take a discovery step. The rest of the new region stays hidden until they travel next to it.

**Later parts.** Another flag, another set of objects, another snapshot written when that flag is set. Start over lists the beginning plus each of those snapshots. Nothing in the Part II rule is special to the number 2.

## If the gate is missing

The failure is: the new hexes are in the hex list every player system already trusts. That is what happens if they are tagged `part.i`, or if the play instance loads the document without reading part flags. A hex with no part id is the other failure: it never loads.

`evaluateMapViewport` will fog any new neighbor of the current hex. Standing on `utility-yard`, `south-pines`, or `lower-stand` shows the southern land as a fog tile. Standing on `road-fork` shows the northern land. The player has not entered the hex, and Part I already shows that it is there.

`canReachHex` will accept one step into that neighbor. `markDiscovered` will record the id, and the save will keep it. Known-area travel will cross it on later trips. The first leak is a single step. The lasting leak is the saved id.

Route drawing stubs a short segment into an undiscovered neighbor that exists in the hex list (`allowStub` in the viewport contract). Extending `compound-road` north, or adding fence samples that fall inside a new hex and leaving that object on Part I, draws that stub during Part I.

`planKnownHexPath` builds its neighbor index from every hex it is given. A hop counter that walks the full hex list and ignores `discovered` — the counter sketched in `part-ii-daily-operations.md` — would measure distance through land the player has not opened. Any new reader of the full hex list inherits the leak.

A story `moveTo` of a new hex id succeeds when the id is loaded. A beat aimed at that hex would place the player there during Part I.

The development audit would paint the new hexes as discovered terrain, because it marks every id in the display list discovered.

`applyOutdoorWorldUpdate` keeps discovered ids that are still in the document it was given. Publishing new hexes into the loaded set of a running Part I game would show them and would not clear a discovery the player had already made.

The same leak indoors: authoring the elevator shaft into `utility-station` and tagging it `part.i` puts it on the station map that loads at slot creation. Adjacent-room fog would show it before Part II. Leaving it untagged hides it from Part II as well.

Loading each part from its own flag, before those readers run, blocks this set together. Refusing the step and still loading the hex leaves the fog tile, the route stub, the audit, and any hop counter that sees the full list. Hiding fog and still loading the hex leaves the step.

Tagging Part II land as `part.i` loads it from the first moment of the slot. Forgetting to set `part.ii` on first power-on leaves that land unloaded for the whole play. Forgetting to set `part.i` when the slot is created leaves the starting map unloaded too. Using `hub.hydro_online` as the Part II flag would be the wrong switch: that flag already means the connect-power action ran, and it is a different fact from “this play is in daily operations.”
