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
| `part.iii` | Part III begins. This proposal does not choose the story moment. | The underground map. The tunnel entrance and the elevator shaft, both findable in Part II, lead there. | Never, during a play. |

Every part is a flag. Part I is not the leftover world that loads when no flag is set. `part.i` is set when the slot is created, and it stays set when later flags are set. A play with only `part.i` is Part I. A play with `part.i` and `part.ii` is in daily operations. A play with all three has the underground as well.

`part.ii` is not `hub.hydro_online`, which the connect-power action already sets, and it is not facility `hydro.online`, which can turn off again. `part.ii` means this play has entered daily operations: keeping the power on, and using the stove, the readers, and the e-buggy.

A running game only moves forward. Loading a save that has `part.i` and not `part.ii` is an earlier moment, not an undo. Within one play a part flag is not removed, so the areas it loaded are not taken away. A snapshot written before part flags existed has none of them. Loading that snapshot sets `part.i` once, because that play is already in Part I. After that write, the flags are explicit. New games set `part.i` themselves at creation.

The notable marks of the transition are the ones the player can use. The new land becomes available to travel, still hidden until entered. The save slot keeps a snapshot of the moment `part.ii` was set, so the player can return to the start of Part II with Part I already done.

## The rule

The world builder authors every part into the world documents. A play instance loads the objects whose part flag is set. `part.i` loads the starting outdoor map and the station. `part.ii` loads its areas on top of that. `part.iii` loads the underground map. A later expansion is another flag and another set of objects. The rule is the same for each.

Discovery is unchanged on a loaded map. A hex stays hidden until the player travels into it. Fog is still the one-step preview of an undiscovered neighbor of the current hex. Known-area travel still crosses only discovered hexes. Loading an area does not discover it, reveal it, or move the player.

A hex is discovered only after it has been loaded. A discovered hex is therefore not a locked hex. Ordinary play has no discovered-and-locked state. A Part I save has not loaded the Part II hexes, so it cannot list them as discovered. After `part.ii` is set, those hexes stay loaded for the rest of that play, and discoveries on them stay discoveries.

The e-buggy is not the gate. Once a hex is loaded, the travel rules already in the game decide whether the player walks or drives. The buggy is why the new land is practical to cross.

## What a play instance loads

Outdoor content stays one ordered document, `outdoor-main`, as [world authoring](../../contracts/world-authoring.md) requires. The utility station stays `utility-station`. The underground is a new map document of its own, not more hexes on `outdoor-main` and not another level slipped into the station grid. This proposal does not choose that map’s geometry.

The documents ship whole, including land the current part cannot meet. Production is a static export. The playable client decides what to load from the flags on the save. Holding later parts out of the export would freeze the smaller world for the life of that build.

Each authored outdoor object carries a part id:

| Object | Part field |
| --- | --- |
| Hex | `part.i`, `part.ii`, `part.iii`, or a later part. Required. |
| Opening, placement, stand | Follows its hex. |
| Fence, stream, route, and any other polyline | Its own part id, because its points already leave the grid. |
| Existing station rooms | `part.i`. |
| New station place the player meets in Part II (the elevator shaft, once it exists) | `part.ii`. |
| Underground map document | `part.iii`. The whole map loads together. |

`fence-run-south` already runs past the southern hexes: a vertical line near x=84 from y=74 to y=−128, while the south point of an r=0 hex of size 44 sits near y=+44. `fence-run-west` runs along y=−128 through the gate. `compound-road` ends at `road-fork`. Those polylines are tagged `part.i` even where a point sticks into space a later hex will occupy. Clipping them by “which hex contains this point” would change the Part I map the day the later hex is authored. A continuation that should stay hidden is a separate object tagged `part.ii`.

Every object names a part. An object with no part id is loaded for no flag. An object whose flag is unset is not loaded. Adding a hex and leaving it unassigned hides it from every part, which is the safe accident. Tagging a Part II hex `part.i` is the leak: it loads at the start of the game. The builder shows the part on the object, the same way for `part.i` as for any later part, and it can filter to one part. The hexes, polylines, and station rooms that exist today are marked `part.i` when the field is introduced, so the current map does not go blank and new objects do not inherit that mark by omission.

The world builder shows every part. It can filter to one part, and dormant parts stay visually distinct for the author. The playable scene never receives the unloaded objects. Its hex list, feature list, route list, fog, travel, known-area planning, barrier search, and story `moveTo` all see the loaded set only. The development movement audit paints every hex in that display list as discovered (`OutdoorScene.vue`). Because the display list is the loaded set, the audit cannot show a dormant part as visited terrain.

The player’s save does not store a separate extent record. The part flags are the record. `discovered` and `discoveredOpenings` stay as they are, and they only name things the play had loaded.

## How a part opens

Creating a slot sets `part.i` and loads the objects tagged with it. That is the same step a later part uses: set the flag once, then load that part’s objects. The Part I map comes up undiscovered except for the hex the new game already stands on, which is the discovery rule the game has today.

When the first successful power-on happens:

1. Set `part.ii` if it is unset. Do this in the same success that records milestone `hydro.online`.
2. Write the Part II save point (below) if this slot does not have one yet.
3. Reload the outdoor map from the documents using the flags now on the save. Part II hexes join as undiscovered ids.

The map document does not set the flag. The power-on success does. A missing or misspelled flag id leaves the extra land unloaded.

If the player is indoors, the outdoor picture does not change until they stand outside. The next time they stand beside a newly loaded hex, that hex is an undiscovered neighbor and the existing fog rule draws it. If they are already on a border hex, the fog appears as soon as the load finishes. The camera stays the fixed gameplay frame. Full-map mode still draws discovered hexes only.

`part.iii` is the same sequence for the underground map: set the flag once, load that map, leave it undiscovered until the player goes there. Setting `part.iii` does not clear `part.ii`. Both entrances stay where they were found.

A part flag does not pull the player into the new area. Fog and steps still come from neighbors of the hex they occupy, or from a transition they choose. The tunnel and the shaft are those transitions. In Part II the player can travel to each entrance and discover it. The transition has no destination map until `part.iii` loads the underground, so the entrance does not go through. After that load, both entrances lead to the same underground map, the home of the small modular reactor.

## Discovery on a loaded map

Dormant land is absent, in the same way a hex that was never drawn is absent.

Today the played outdoor map is fourteen hexes, axial q from −2 to 3 and r from 0 to 3, and it is not a filled rectangle. Pixel y decreases as r increases, so increasing r is north. The southern edge is r=0: `utility-yard`, `south-pines`, `lower-stand`. The road north ends at `road-fork` (q=−1, r=3). `upper-gorge` is already on this map, west of the fork. There is no hex with r<0 and no hex north of r=3. The station document has fifteen rooms and no elevator, shaft, tunnel, or underground.

Fog (`evaluateMapViewport` in `game/src/lib/maps/composables/useHexMapViewport.js`) looks up the six axial neighbors of the current hex in the hex list it was given. A neighbor that was not loaded is not a fog tile. With only the fourteen hexes loaded, the southern edge shows no southern fog, and `road-fork` shows no fog further north. That is the Part I edge.

`canReachHex` in `useOutdoorMovement.js` refuses a hex missing from `hexById`. For a loaded undiscovered hex, it allows one adjacent step. Known-area planning (`planKnownHexPath`) returns no path unless both ends are discovered, and it walks only discovered neighbors. `markDiscovered` runs when `currentId` changes, and the save keeps the list.

Unloaded hexes are excluded before those functions run. They are not fog, not a step, not a known-area hop, not a route stub, and not a barrier the player can search. A story `moveTo` of an unloaded id fails the same way a move to an unknown id fails today.

When `part.ii` is set, the new hexes load as undiscovered. The player sees fog from a neighboring hex they already occupy, steps in, and that step records the discovery. Hexes farther in stay fully hidden until the player is next to them. Known-area travel crosses a new hex only after it has been entered. Because the flag is not removed, that discovery is never locked afterward.

Openings on a new hex stay out until the hex is loaded. After that, a hidden opening is still found by search, and an obvious one is still obvious. The Part I gate and the hole in `south-pines` are passages inside the current map. They are not the part gate.

The underground map uses the discovery rules of whatever geometry it is given. Those rules start when the map loads. Finding the tunnel mouth or the shaft in Part II records a discovery of that entrance on the map that already had it. It does not discover the underground.

## Save point at the start of Part II

Saves today are three `localStorage` slots (`useSaveGame.js`, `SAVE_SLOT_COUNT` is 3). Each slot is an independent game. One slot is the active play. Saving overwrites that slot’s current snapshot.

The Part II save point is a second snapshot stored with the slot, not a fourth slot and not one of the other two games. It is written once, on the success that sets `part.ii`, before any Part II travel. Later saves of that slot update the current snapshot and leave the save point alone.

The snapshot is a full player state at that moment: place, clock, holdings, flags including `part.i` and `part.ii`, milestones including `hydro.online`, and discoveries as of power-on. The Part II hexes are loaded and undiscovered. Part I progress is inside the snapshot. The player is wherever the power-on succeeded, which today is the control room.

`part.i` does not write a second snapshot. The slot’s creation is that moment, and returning all the way to a new game would drop the Part I progress this save point is meant to keep. The open question about a Part III save point is the same kind of choice for that later boundary.

Returning to it loads that snapshot back into the same slot as the current game. Play in that slot after the save point is replaced. The save point remains, so the return can be used again. The other two slots are untouched. A player who wants to keep the later Part II run saves it into another slot first, then returns.

Loading another slot that has `part.i` and not `part.ii` is loading a Part I game. It does not clear flags on a different slot, and it is not the save point.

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

The tunnel entrance is one of those Part II places. The player can travel to it and discover it. The elevator shaft is a place the player can find in Part II as well. It does not exist in the station document today, so when it is authored it is tagged `part.ii` and stays unloaded during Part I. Neither entrance enters the underground until Part III.

Until `part.ii` is on the save, a player on `utility-yard` or `road-fork` gets the edge they get today: fewer than six neighbors, no fog where the new land will be, no step off the map.

After the flag, a player on that edge sees fog on the new neighbors and can take a discovery step. The rest of the new region stays hidden until they travel next to it.

**Part III, flag `part.iii`.** Loads the underground map. The tunnel entrance and the elevator shaft both lead to that map, which is where the small modular reactor is. Further outdoor land, if a later part adds any, is another flag and another set of outdoor objects. The underground is the case that is a new map rather than more hexes.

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

## Open questions

1. **Returning to the Part II save point replaces later play in that slot.** The other two slots are other games. A player who wants to keep the run they are leaving saves it into another slot first. Should the return instead keep the abandoned run automatically?

2. **Should `part.iii` write the same kind of save point** when the underground map first loads?

3. **What geometry is the underground map?** The load rule is the same either way. The station is a grid, the outdoors is hexes, and this proposal has not chosen which kind the new map is.
