# Map extent expansion

| | |
| --- | --- |
| **Date** | 2026-12-09 |
| **Status** | Proposal. Not a contract, and not an implementation plan. |
| **Scope** | How the playable outdoor map grows when a milestone is recorded. The worked example is the step from the current map to the Part II map. |

This document stands on its own. The story drafts beside it (`storyboard.md`, `part-ii-daily-operations.md`) describe a plot. This one does not. Where a draft names a milestone or a place, this proposal uses that only as evidence of what the game records today.

## Open questions

These are the forks the current map, the discovery rules, and the milestone contract do not settle. The rest of this proposal is written so it can be judged without an answer, and the spots that depend on an answer say so.

1. **Which recorded fact is “hydro power is connected”?** The worked example opens the larger map the first time the player connects hydro power. The action that does that today (`connect-power` in the utility station) sets flags `hub.hydro_online` and `hydro.level-1-complete`, and sets facility fields `hydro.online` and `hydro.startupComplete`. It grants no milestone. The milestone catalog’s example id `hydro.online` is not written by that action. `part-ii-daily-operations.md` uses a different id, `station.power-on`, granted later by a badge choice, after the plant is already on. `hasMilestoneOrFlag` in `game/src/composables/storyArcModel.js` treats a flag as satisfying a milestone check. Facility `hydro.online` can be cleared again. A map extent needs a fact that stays recorded. Which id should the Part II extent name, and does the gate read milestone records only, or a flag as well?

2. **Does the extent stay open if that record disappears?** `grantMilestones` in `game/src/composables/useStoryArc.js` writes a milestone once and leaves it. Nothing in that path deletes one. If a later tool or a renamed id makes the record absent, two behaviors differ. A live check removes the extra hexes while a player may be standing on one. The existing content-update path (`applyOutdoorWorldUpdate` in `game/src/composables/worldRuntime.js`) then sends that player to the map’s start hex and replaces their stand. A latch on the save keeps the extent open after the record is gone, and needs its own field. This proposal can be evaluated as a live check against a record that, today, is not removed. The stranded-player case is undecided.

3. **Do later expansions stay on the outdoor hex map?** Part III in the story notes is underground: rooms in the utility station, reached from inside the building. Indoor rooms have their own discovery fog (`isRoomFogged` / `isDiscovered` in `game/src/lib/maps/composables/useGridMapInteractions.js`). An outdoor extent can be repeated for a later ring of hexes with no indoor data. Covering the underground with the same gate means an extent also names rooms and exterior nodes. This proposal specifies outdoor hexes, features, and routes. It does not add room fields until that question is answered.

4. **What happens to a discovery recorded for a hex that is outside the active set?** The save stores `discovered` as a list of hex ids. While an extent is locked, those hexes are not on the map the player sees, so a stored id has nothing to draw. When the extent later opens, two behaviors differ. Keeping the id means a hex the player entered earlier (a leak, a dev teleport, a content experiment) appears as already known land. Dropping ids that are outside the active set means every opening of an extent starts fogged, and a visit made while the hex was inactive is forgotten. Current world updates drop a discovered id only when the hex is gone from the document entirely.

5. **Is one milestone id enough?** The rule below is one id per extent, because the request is “a milestone.” An extent that should wait until several milestones are all recorded needs a list. This draft has no such list.

## The rule

The authored outdoor map may contain more land than the player can meet. The **active extent** is the only land the playable game uses. It is the base extent, plus every expansion extent whose milestone is recorded on the save.

Hexes, and the features and routes that belong with them, stay out of that set until the milestone is recorded. Putting them in the world document does not put them on the player’s map.

Discovery is unchanged inside the active set. A hex in the set stays hidden until the player travels into it. Fog is still the one-step preview of an undiscovered neighbor of the hex the player is standing in. Known-area travel still crosses only discovered hexes. The milestone adds hexes to the set. It does not discover them, reveal them, or move the player.

The same rule accepts a later expansion: another extent, another milestone id, more hexes. Part II is the first use. Part III, if it is more outdoor land, is the next record in the same list. Question 3 is the case where Part III is rooms instead of hexes.

The e-buggy is not the gate. Once a hex is in the active set, the travel rules already in the game decide whether the player walks or drives into it. The buggy is why the new land is practical to cross. It is not why the land exists.

## What the active set is made of

Outdoor content stays one ordered document, `outdoor-main`, as [world authoring](../../contracts/world-authoring.md) requires. The document ships whole, including land the player has not reached. Production is a static export of that document; the playable client applies the filter. Holding the extra land back at export time would freeze the smaller map for the life of that build.

An **extent** is a named group in that document:

| Field | Meaning |
| --- | --- |
| `id` | Stable name. `part-i` is the base. `part-ii` is the worked example. A later part is another id. |
| `milestone` | Milestone id that adds this extent to the active set. The base extent has none. It is always active. |
| `hexes` | Hex ids that belong to this extent. |
| `features` | Feature ids that are not implied by a single hex: fences, the stream, and any later polyline. |
| `routes` | Route ids, for the same reason. |

Membership is explicit. A hex listed on no extent is not in the active set. An expansion whose milestone id is missing, unknown, or not on the save is not in the active set. Adding a hex in the builder and forgetting the extent leaves it invisible and unenterable. That is the safe accident.

A hex listed on two extents is in the active set when either extent is active. Listing a base hex again on a later extent changes nothing. Listing it only on a later extent removes it from Part I. The start hex `origin` belongs on the base extent.

Objects that already name one hex follow that hex. Openings do this today (`compound-gate` is on `gate-woods`, `south-pines-hole` is on `south-pines`). A placement or a stand does too. When the hex is outside the active set, the object is outside it. Those objects do not need their own row.

A polyline does not follow a hex, because its points already leave the grid. `fence-run-south` is a vertical line at about x=84 from y=74 to y=−128. With pointy-top hexes of size 44, the southern point of an r=0 hex sits near y=+44. The fence’s south end is past every hex that exists. `fence-run-west` runs along y=−128 through the gate. `compound-road` ends at `road-fork`. Those objects take an extent id of their own. Clipping them by “which hex contains this point” would change Part I the moment a locked hex is drawn around a point that already sticks out. An inactive extent contributes none of its polylines. A continuation that should stay hidden is a separate object on the later extent, not a longer copy of the Part I fence or road.

The player’s save does not gain an extent field under the live-check reading (question 2). Milestones are already on the save. `discovered` and `discoveredOpenings` stay as they are. Question 4 decides whether a discovered id for an inactive hex is kept.

Authors keep seeing the whole document. The world builder already draws every hex, with no fog. The playable scene uses the active set for the hex list, the feature list, the route list, fog, travel, known-area planning, barrier search, and story moves that call `moveTo` with a hex id. The development movement audit currently paints every hex in the display list as discovered (`OutdoorScene.vue`). That overlay uses the same display list as play. The active set is that list, so the audit cannot show locked land as visited terrain.

## How a gate opens

On each play session, and when story or world content refreshes:

1. Start with the base extent.
2. Add each expansion whose `milestone` id is present in `gameState.milestones`. Question 1 is whether a flag counts as present. Question 2 is whether a missing record removes an extent that was open earlier in the same save.
3. The active hex set is the union of those extents’ hexes. Features and routes are the union of their lists, plus hex-keyed objects whose hex is in the set.
4. Player systems read that set. They do not read the rest of the document.

The map document does not grant the milestone. Story, or the action that connects the plant, records it the way `grantMilestones` already records one. The extent only names the id. A wrong id fails closed: the land stays out.

Opening an extent while the player is indoors changes nothing on screen. The next time they stand outdoors beside a new hex, that hex is an undiscovered neighbor, and the existing fog rule draws it. Opening an extent while they already stand on a border hex does the same thing immediately. The camera stays the fixed gameplay frame. Full-map mode still draws discovered hexes only, so the new region does not appear as a revealed continent.

Extents do not require each other. A later extent whose hexes do not touch the active set cannot be entered and cannot show fog, because fog and steps both come from neighbors of the current hex. Adjacency is the connection. A milestone on a disconnected pack does not teleport the player there.

## Discovery against a locked extent

Locked land is absent, in the same way a hex that was never drawn is absent.

Today the played map is fourteen hexes, axial q from −2 to 3 and r from 0 to 3, and it is not a filled rectangle. Pixel y decreases as r increases, so increasing r is north. The southern edge is r=0: `utility-yard`, `south-pines`, `lower-stand`. The road north ends at `road-fork` (q=−1, r=3). `upper-gorge` is already on this map, west of the fork. There is no hex with r<0 and no hex north of r=3.

Fog (`evaluateMapViewport` in `game/src/lib/maps/composables/useHexMapViewport.js`) looks up the six axial neighbors of the current hex in the hex list it was given. A neighbor that is not in that list is not a fog tile. With the active set limited to the fourteen hexes, standing on the southern edge shows no southern fog, and standing on `road-fork` shows no fog further north. That is the Part I edge the player has now.

`canReachHex` in `useOutdoorMovement.js` refuses a hex missing from `hexById`. For a hex that is present and undiscovered, it allows one adjacent step. Known-area planning (`planKnownHexPath`) returns no path unless both ends are discovered, and it walks only discovered neighbors. `markDiscovered` runs when `currentId` changes, and the save keeps the list.

So a locked hex is excluded before those functions run. It is not fog, not a step, not a hop on a known-area path, not a route stub, and not a barrier the player can search. Story code that calls `outdoor.moveTo(hexId)` fails the same way a move to an unknown id fails today, because the hex is not in the set.

When the milestone is recorded, the new hexes join the set as undiscovered ids. The rules above then apply to them without a second discovery system. The player sees fog from a neighboring hex they already occupy, steps in, and that step records the discovery. Hexes farther inside the new region stay fully hidden until the player is next to them. Known-area travel starts to cross a new hex only after that hex has been entered.

Openings on a new hex stay out until the hex is in the set. After that, a hidden opening is still found by search, and an obvious one is still obvious. The Part I gate and the hole in `south-pines` stay on the base extent. They are passages inside the current map. They are not the extent gate.

Question 4 is the only discovery exception: a save that already lists a new hex in `discovered` before that hex joins the active set.

## Worked example

**Base extent `part-i`.** No milestone. Hexes:

`utility-yard`, `south-pines`, `lower-stand`, `the-flats`, `west-slope`, `center-pines`, `east-pines`, `origin`, `lower-gorge`, `gate-woods`, `north-bend`, `far-pines`, `upper-gorge`, `road-fork`.

Polylines: `mountain-stream`, `fence-run-south`, `fence-run-west`, `compound-road`, `gorge-access-drive`, `station-driveway`.

Hex-keyed openings stay with their hexes: `compound-gate`, `upper-gorge-bridge`, `the-flats-ford`, `south-pines-hole`.

This is the map the player has during Part I. The fence and the closed gate still block movement inside it. The extent rule does not replace those barriers.

**Expansion `part-ii`.** One milestone, the fact from question 1. One extent, two regions, because both open together:

- Hexes south of the station, past the r=0 edge, on the side of the fence the south run already points into (mostly the compound beyond the station).
- Hexes the road continues into past `road-fork`. `upper-gorge` is not one of them.

Those hexes are not authored in this proposal. When they are, each new hex id goes on `part-ii` and on no earlier extent. A new stretch of fence or road is a new feature or route on `part-ii`. The existing south fence and the existing road stay on `part-i`, so Part I keeps the line it already draws past the grid.

Until the milestone is on the save, a player on `utility-yard` or `road-fork` gets the edge they get today: fewer than six neighbors, no fog tile where the new land will be, no step off the map.

After the milestone, a player standing on that edge sees fog on the new neighbors and can take a discovery step. The rest of the new region stays hidden until they travel next to it. Driving makes those steps cheap. Walking uses the same steps.

A later part adds `part-iii` the same way, with its own milestone and its own hexes, features, and routes. Question 3 is open if that part is underground rooms rather than hexes. Question 5 is open if that part should wait on more than one milestone.

## If the gate is missing

The failure is: the new hexes are in the hex list every player system already trusts.

`evaluateMapViewport` will fog any new neighbor of the current hex. Standing on `utility-yard`, `south-pines`, or `lower-stand` shows the southern land as a fog tile. Standing on `road-fork` shows the northern land. That is visibility during Part I. The player has not entered the hex, and they can already see that it is there.

`canReachHex` will accept one step into that fogged neighbor. `markDiscovered` will record the id, and the save will keep it. Part I then contains a visited hex that was supposed to wait for the milestone. Known-area travel will cross it on later trips, because it is discovered. The first leak is a single step; the lasting leak is the saved id.

Route drawing stubs a short segment into an undiscovered neighbor that exists in the hex list (`allowStub` in the viewport contract). Extending `compound-road` north, or adding samples of `fence-run-south` that fall inside a new hex, draws that stub during Part I.

`planKnownHexPath` builds its neighbor index from every hex it is given. A hop counter that walks that index and ignores `discovered` — the counter sketched in `part-ii-daily-operations.md` — would measure distance through land the player has not opened. The current planner refuses undiscovered ends, so it does not itself walk into fog. Any new reader of the full hex list inherits the leak.

A story effect that moves the player to a hex id succeeds when the id is in `hexById`. A beat aimed at a new hex would place them there during Part I.

The development audit would paint the new hexes as discovered terrain, because it marks every id in the display list discovered.

`applyOutdoorWorldUpdate` keeps discovered ids that are still in the document. Publishing the new hexes to a running game would not hide them, and would not clear a discovery the player had already made.

A gate that filters the list before those readers run blocks this set of failures together. A gate that only refuses the step leaves the fog tile, the route stub, the audit, and any hop counter that sees the full list. A gate that only hides fog leaves the step, if something else still calls `moveTo`.

Two quieter failures remain even with the filter. A milestone id that Part I already sets, for a different reason, opens the land early. A milestone id that nothing grants leaves the land closed forever. Both are authoring mistakes. The first is the one that breaks Part I. Question 1 is what makes the worked example one or the other: `hub.hydro_online` is set by the connection action today, and `station.power-on` is a later badge that the connection action does not set.

## What this proposal leaves alone

Story beats, the buggy’s charge and range, barrier behavior inside Part I, and the shape of the unmapped ground. Indoor room discovery, until question 3 says an extent should name rooms. Save fields, until questions 2 and 4 say the live milestone check is not enough.
