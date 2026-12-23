# 7. Act 2 and the train

Act 2 is not a separate game mode bolted on; it is state carried on
the `Dungeon` class as statics, persisted as additive keys in the
ordinary run save, and presented by a dedicated world scene
(`scenes/world/world.tscn` → `scripts/world/world_root.gd`). Two
pure-derivation generators do the heavy lifting: `WorldGen` (the
world itself — see [04](04-world-and-generation.md)) and `FloorGen`
(building interiors, synthesized identically on every peer; a floor
is never replicated).

## The reveal flow (Act 1 → Act 2)

- **Arming rule:** the reveal can fire when the Warlord level is
  cleared while either (a) the Act 1 axis is at its final step, or
  (b) the run is axis-closed at level ≥ 6. A beelined early Warlord
  clear below 6 does **not** arm.
- **Trigger:** every level-clear path funnels through
  `complete_level_objective()`; its server-only block fires the
  reveal only if not already revealed, the theme is `warlord`, and
  the arming rule holds. `revealed` is the once-only latch.
- **Server beat:** sets `revealed = true`, `buildings_cleared = 1`
  (the home building counts as cleared the moment the reveal lands),
  computes the home anchor, seeds the home ledger, saves, and
  broadcasts the reveal.
- **Home anchor:** pure derivation — the settlement center nearest
  the world origin over the generator's own lattice search; the
  reserved rect is the current arena footprint centered on it.
  Identical on every peer. The home *building* derives from the
  anchor; its **doorstep** — not its center — grounds the building on
  the terrain.
- **Home ledger:** the home building's six floors *are* the six Act 1
  themes, so its floor mask is pre-stamped complete and counted once.
- **Per-peer sequence** (server-origin guarded, idempotent): retires
  the RTS layer for the run (command camera and RTS HUD are freed),
  shows the owner's verbatim toast — *"congratulations on beating
  warlords domain, welcome to the real world."* — builds the world
  vista behind a loading screen (a streamer rooted one shaft-height,
  18 m, below the arena with the home plot suppressed), waits for the
  inner chunk ring **bounded at 3.0 s** (the drop proceeds anyway,
  never a soft-lock), swaps the sky, sinks the arena walls over
  2.5 s, then creates the rooftop door in the annex hall. The vista
  streamer stays attached and follows the local player afterward.

## World mode

`act2_context` is `""` (still Act 1) or `"world"`. Sibling statics
hold the cleared-building list, the anchor building and doorstep, the
last transition, the floor ledger, and `world_time`.

The world scene is **per-peer**: each peer runs its own `WorldRoot`
and streamer focused on its own player; the world is derived data
with no shared streaming state and no server arbitration. Party
members arrive independently. `WorldRoot` owns: the clock-driven
environment (all presentation derived locally from `world_time` —
see [04](04-world-and-generation.md) §"The day cycle"), the home
building's standalone assembly on the reserved plot, the entry
ready-gate, the local player's spawn, a light presence protocol, and
the death pipeline (street death respawns at the record's anchor
doorstep).

**Entry arming:** because the door's transition RPC can fail
silently, the world scene itself inspects arrival state and returns
*already / armed / refused / skipped* — an unarmed arrival is
repaired loudly or refused loudly, never silently poisoned into
later saves. **State pull:** a fresh-join client whose statics were
never restored requests the server's reveal+Act 2 snapshot (in the
run record's own shape, restored through the same functions a
continue uses), retrying every 2 s until started; door-entry and
continued-run flows already have statics and skip the pull.

## World entry routes (all of them)

1. **Rooftop door** — created in the annex hall only at the reveal
   beat (never pre-placed — the no-clues rule). Using it is a
   **per-peer** transition (Act 2 splits the party by design):
   capture own state, the transition stamp executes the save on the
   server, the peer's body is scrubbed from the dungeon for those
   staying behind, and the peer hops alone to the world scene,
   spawning at the home doorstep.
2. **Walk-off** — walking off the arena edge after the reveal: the
   same collective record stamp and scrub, but the landing point
   rides with the transition and the peer spawns where they landed,
   not at the doorstep. Fires exactly once per departure.
3. **Continue / join** — the session layer restores reveal+Act 2
   state and loads the world scene directly when the record's
   context is `"world"`.
4. **Building exit** — leaving a building's ground floor by its
   street exit returns the party to the world scene, spawning at the
   doorstep.

**Spawn placement priority in the world:** walk-out point if set →
train-disembark station platform if set → the player's own restored
street position → the record's anchor doorstep. Y is always
re-sampled from the terrain function.

## Building clearing in the world

- **Entering:** every playable building's street door carries a
  transfer trigger. Using it is a **party-together** transfer into
  the building's ground floor (the whole party gathers; a second
  building's door cannot be used while the party is inside one —
  emergent from the scene shape, no separate lock). The door also
  hosts the building's clear-time board (top 5) in a door panel.
- **Inside:** floors are synthesized from the building record + floor
  index + danger index, identically on all peers; the hard contract
  is floor-count parity with the exterior shell — the footprint is
  cheated (arena-scale scenes), the count is not. The home building
  is the one authored exception: its floors are the six Act 1 themes
  in order. Transfers inside are per-floor surfaces: the elevator cab
  (its panel offers exactly the floors the access rule admits), stair
  up (frontier + cleared floors only), stair down (always), and the
  ground-floor street exit. There are no walkable in-world stairs. A
  party wipe inside a building transfers to its ground floor — never
  a run erasure.
- **The clear spine:** a floor clear stamps a bitmask ledger on every
  peer (server-origin guarded); when the mask completes the building
  and it is not already counted, `buildings_cleared` increments —
  exactly once per building. **Every** floor clear persists
  (loaded-dict-first): the counter, the whole Act 2 record, and
  `world_time`. Replay tiering reads the same ledger: a replayed
  floor pays consumables + XP only, no gear.
- **Leaderboards ride the same spine:** completing a building
  computes the attempt's clear time (danger index read *before* this
  clear's increment) and every peer posts it under its own Steam
  account; count changes broadcast the most-buildings-cleared post.
  No Steam → the upload silently no-ops; the toast still shows.

## The train system (issue #244)

**Model — pure derivation, server-owned progression.**
`scripts/world/train_network.gd` (~2,600 lines) reads no run state:
every function takes (seed, discovered set, home center, home
station) and derives the identical graph on any peer. The server owns
only the **discovered set** (progression); the graph itself is never
saved or shipped.

- **Discovery:** the discovered set holds city lattice keys,
  append-only — discovery never un-discovers; every mutation bumps a
  set version. The initial ring is every city within 24 chunks of the
  home center, initialized server-side at first world entry. The
  expansion ring is every city within 16 chunks of a first-arrived
  city, applied on the arrival beat. One applier serves all paths;
  mid-session growth syncs by RPC. A manual chart Refresh re-grants
  the initial ring + the current stop's ring with **no chaining**,
  plus the owner's scout amendment: the nearest two unmapped cities.
- **Graph (shipped rule, #261):** a descent-parent backbone plus
  3-nearest lattice links; every ranking is by (distance, gx, gz,
  key) over settlement centers, so structure depends only on (seed,
  home center). Routing between nodes is Dijkstra over edge lengths;
  track geometry is then routed around building rects with an A* +
  smoothing/verification pipeline and graded to terrain. Station
  points derive from the home doorstep. (The file's header preserves
  the superseded original edge rule as a design record — see
  findings.)
- **Derivation threading:** deriving the bundle (graph + geometry +
  persisted record) is heavy, so it runs on the WorkerThreadPool from
  a snapshot; consumers (chart, consist, confirm) wait on publication
  rather than deriving on the main thread. The frozen record persists
  to disk per set version and is reloaded on re-entry; leaving the
  world releases the in-memory derivation.
- **State machine (server-owned):** `Dungeon.train_state` has the
  shape `{status: idle|moving|stopped, at, course, legs, path,
  duration_msec, riders, empty_run}`. It is **session-only** — a
  fresh session starts the train idle at home; only the discovered
  set persists. All transport lives in NetworkManager's train block:
  state broadcasts carry the server's elapsed milliseconds and each
  receiver stamps its own local departure tick — peers share no
  clock, so train position is a pure function of (state, elapsed)
  computed identically everywhere, with **no per-frame position
  RPCs**. Speed is 28.0 m/s, marked a placeholder; ride duration =
  path length / speed.
- **Boarding:** the physical train in the world scene is a live
  consist owned by `WorldRoot` (locomotive + car + open-platform
  caboose; box meshes derived from the network module), its transform
  driven every frame by the position function. A boarding area hangs
  off it, visible/promptable only while the train stands at a
  station; interacting captures the player's state and asks the
  server's roster grant, which hops the rider into the car interior
  scene. Boarding is individual, at the train where it stands.
- **The car:** a deterministic car shell, 4 aisle spawns, scrolling
  window scenery, sliding doors locked during the ride, an in-car
  GPS terminal (the primary chart surface), disembark and mid-ride
  **walk-out** zones — walk out the caboose's open rear platform
  mid-ride; the landing derives from the train position + caboose
  rear offset and is consumed once, never saved/synced. The interior
  scene is now world-rides only: the Act 1 hub ride was removed in
  #281 and the elevator cab is the between-level vehicle.
- **Course plotting:** the GPS chart is a pan/zoom 2D canvas over the
  derived network — discovered nodes only — opened from the in-car
  terminal or a station's GPS terminal. Tap appends a destination,
  tap again removes; the routed path and pass-throughs are drawn,
  with a ride-time estimate. The draft is shared, last-editor-wins,
  destinations only. **Confirm** requires: server, train idle,
  confirmer is a rider. Departure validates the *whole* course up
  front (first node = current node; every node home or discovered;
  every leg routable — any failure refuses the whole confirm, draft
  unconsumed), then departs **leg-wise**: the train stops at every
  plotted node. While moving, confirms and summons both refuse — the
  moving state itself is the course lock.
- **Stops and arrival:** at an intermediate plotted node the status
  becomes `stopped` — the train stands boardable until a rider
  continues. At the final node it settles `idle`. Every plotted-city
  arrival fires the expansion loop. A rider can leave the car at a
  stop or by walking out.
- **Summon:** a station terminal can call the train in when it stands
  idle *elsewhere* with **no riders aboard** — an empty run to that
  station; aboard riders block a summon because they hold the train.

## Location saves — the Act 2 record

One record, many writers, one restore. `act2_record()` builds:
context, cleared list, train cities, anchor building, anchor
doorstep, last transition, floor key/index, floor masks, floor
counted — plus, **only in world context**, per-player positions. It
is stored as the run's `act2` key alongside `world_time`.

Writers (all loaded-dict-first through SaveManager): the transition
stamp (server executes), every floor clear, the periodic clock beat
(no-ops while context is `""`), and building exit. The reveal has its
own three-key save.

**Street positions (#237):** in world context the record also carries
each visible player's street position `[x, z]`, keyed by **Steam
ID**, sampled live at build time on the peer building the record. The
invariant is structural: sampling is gated on a world scene existing
in the tree, so a dungeon-scene transition stamp can never write
dungeon positions as world positions; unresolvable Steam IDs get no
entry (never a guessed key); Y is never stored — arrival re-samples
it from terrain. Continues land at transition points or the player's
own restored position, never mid-street by accident. (Verification
note: because the last-stood chunk may not be in the local WorldCache
on a cold machine, spawn/continue checks must exercise the
empty-cache case explicitly — see
[09-development-workflow.md](09-development-workflow.md).)

**Restore** validates per entry: malformed train-city keys are
dropped before they can reach the derivation; positions must be
2-number, finite, within a ±1,000,000 sanity bound, corrupt entries
dropped individually; and a legacy-shape heal converts a raw-Vector3
transition point (stamped by two since-fixed writers) into the
canonical array form so old saves in the wild can't error arrivals
forever. A full reset zeroes everything — train state and draft
included — for fresh runs.
