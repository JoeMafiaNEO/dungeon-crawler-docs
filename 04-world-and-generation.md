# 4. The world and procedural generation

HinterGald has **two different generated worlds**, built by two
different generators with two different determinism strategies:

- **Act 1 arena levels** — one self-contained arena per level, built by
  the `Dungeon` scene from a `LevelTheme` resource + one integer seed
  via `ProcGen`. Contract (`dungeon.gd:3-6`): the server picks
  theme+seed, **every peer runs the generator locally and builds a
  byte-identical map, so only the seed crosses the network**;
  gameplay (waves/mobs/loot) is server-authoritative.
- **Act 2, "the real world"** — an effectively unbounded city/terrain
  world generated chunk-by-chunk by a hash-based generator
  (`WorldGen`) and streamed around each player. Buildings in that
  world have enterable multi-floor interiors synthesized by
  `FloorGen`, which reuses the Act 1 dungeon machinery for the actual
  floor levels.

## How an Act 1 floor is generated

Entry point: `Dungeon._ready()`. Three mutually exclusive level
sources, in priority order:

1. **Act 2 building floor** — theme and seed are *synthesized* by
   `FloorGen` from the building record; a pending designed level may
   be consumed at this seam (see
   [08-level-designer-and-workshop.md](08-level-designer-and-workshop.md)).
2. **Authored special layout** — the Mason's Vault: a hand-authored
   layout, "never procgen, never baked."
3. **Baked or procgen** — a shipped pre-generated scene for pinned
   cycle-1 levels if one exists; otherwise
   `ProcGen.generate(theme, seed)`.

**Themes are pure data.** A theme (`data/levels/theme_<id>.tres`,
loaded at runtime; an unknown id warns and falls back to village)
exports grid size/cell size, palette/sky/fog, obstacle and prop
tables, a mob mix (id→weight), HP/damage scales, a boss id, a puzzle
key count, a maze flag, fishing/farming flags, and a heightmap
profile. New themes need no engine code.

**Rotation and cycles.** The legacy cycle rotation is
`[village, dungeon, depths, supermarket, warlord]`, indexed modulo 5,
with warlord swapped for the apex arena on apex cycles. The Act 1
axis instead uses a six-level order (Misty Docks is step 4, Warlord
closes it). Cycle scaling: on a duplicated theme resource (the `.tres`
is never mutated) the grid grows +40 per cycle capped at 96 (apex
exempt — a fixed colosseum) and puzzle keys grow +1 per cycle capped
at 8. Warlord instead scales its grid by *player count* (48/72/96/96
for 1–4 players).

**Seeds and determinism.** A *fresh* entry to a baked cycle-1 level is
forced to the theme's pinned seed from the bake manifest; all other
flows keep their rolled seed. Baked levels carry a SHA-256 content
hash verified in the multiplayer handshake; procgen levels carry no
hash — "their identity is the seed." The server's own gameplay RNG is
deliberately **not** seeded deterministically — determinism covers
the *map*, not gameplay rolls.

**The danger model** is a single function: per-theme danger tiers ×
tier multipliers {1.0, 1.3, 1.7, 2.2} × `1.15^(level−1)` depth growth.
It is the one source for mob HP/damage, XP, and loot sell values. Mob
HP additionally scales by host difficulty and a **team-damage
adaptation** (average player damage / 15, uncapped by the owner's
ruling — see the findings chapter for the tension between this and
the Director's "never rubber-bands" header).

## ProcGen internals

`ProcGen.generate(theme, seed)` is a pure function of (theme, seed):
exactly one `RandomNumberGenerator` seeded with `seed + theme-id
salt`, never touching global RNG, never iterating Dictionaries.
Pipeline: zeroed grid → border walls → obstacle blobs (weighted,
convex, with the spawn clearing kept free) *or* maze carving for
maze themes (recursive backtracker from center; dead ends recorded
for key placement) → connectivity enforcement → props → torches →
spawns (14 mob, 4 player) → optional fishing ponds/farm plots,
strictly gated by theme flags so base themes' RNG draw order is
unchanged.

The output is a `LevelLayout`: a byte grid (FLOOR/WALL/OBSTACLE),
props, torches, player/mob/**boss** spawn lists, maze dead-ends,
ponds, fishing spots, farm plots. Its `fingerprint()` produces a
canonical string used by tests and the bake hash to prove cross-peer
identity. The dungeon then builds geometry from the layout, including
optional heightmap terrain derived deterministically from the seed
for opted-in themes.

## Waves and the AI Director

Wave flow: **5 waves** (`TOTAL_WAVES`), at most **8 mobs alive**,
spawned one per 1.1 s tick. There is **no auto-countdown** — the host
starts each wave manually (a server-only RPC with the standard sender
guard). A stall watchdog force-clears a wave only on a true
no-progress stall. A final wave with a boss id is a boss wave (boss +
4-mob honor guard); otherwise every wave's composition comes from the
Director. Clearing the final wave fires the clear sequence exactly
once: a loot shower, then a **key hunt** — the theme's puzzle keys
scatter (maze dead-ends preferred) and collecting all of them clears
the level. Misty Docks is the one endless-waves theme: the host may
keep starting waves past the finale.

**The Director** (`scripts/systems/ai_director.gd`) is a
Risk-of-Rain-2-style credit system. Per wave, budget =
`(50 + 25·wave) × player_count`, plus 10 credits/sec accrual with
carry-over. Composition drafts round-robin through shuffled role
buckets (melee/fast/ranged/counter/heavy; a priced menu from 5 to 30
credits), then spends leftovers upgrading the priciest mobs
normal→elite→champion at 40 credits per step. Composition is computed
**only on the server** and each spawn is replicated individually —
which is why the Director's internal use of global RNG does not break
the map-determinism contract.

**Mode exceptions** (all skip waves): the Supermarket (no waves —
collect and sell to a cash goal of `500 + 250·cycle`), Warlord (the
RTS match), and the Mason's Vault (a player-paced mechanism chain, no
waves or keys).

## The Act 1 axis and the reveal

Departing Warlord closes the axis permanently; a Vault detour holds
the step; entering any of the six axis levels sets the step to that
level's index. Legacy saves derive their step from theme position
with a drift tolerance, and a legacy save still inside the sequence
is routed straight to Warlord's Domain on continue.

The reveal arms when the axis is complete (or, for axis-closed runs,
at level ≥ 6). On the qualifying Warlord clear, the server computes
the **deterministic home anchor** — the settlement center nearest the
world origin, derived from the world generator's own settlement
functions, identical on every peer — and broadcasts the reveal. The
cinematic: a toast (the owner's verbatim string) while the inner
chunk ring builds behind it, bounded by a 3.0 s ring bound (the drop
proceeds anyway, never a soft-lock); RTS clutter fades; arena walls
sink and free; the sky swaps; a rooftop door appears in the station
annex. The home building has six floors — the six Act 1 levels —
which is why its ledger entry starts pre-cleared.

## The Act 2 world generator (WorldGen)

`WorldGen.generate_chunk(cx, cz, seed)` is a **pure function with no
RNG state at all**: every random choice is an integer hash of (seed,
coordinates, layer salt). `WORLD_SEED = 20261023` is a compile-time
constant — **the world is the same world for every run and every
player**; runs differ in progression state, not geography. A chunk is
128 m = 16×16 lots of 8 m. Layers, in order:

1. **Settlement lattice** — the world is divided into 8×8-chunk cells;
   each cell rolls empty (55%) / village (35%, radius 1–2 chunks) /
   city (10%, radius 4–6 chunks), its center jittered by hash. A
   density function gives a smooth density plus the dominant
   kind/center at any point.
2. **Roads** — segments connect each settlement to its nearest
   neighbors; lots within 6 m of a segment are ROAD. Train-track
   segments carve an analogous no-build corridor.
3. **Terrain** — two octaves of hash value-noise; height flattens
   toward settlements (a density-blended plateau) and cuts road beds.
4. **Lots and buildings** — per lot: road → ROAD; density ≤ 0.02 →
   EMPTY; otherwise a building may anchor (floor caps by kind and
   density: cities taper 8→2, villages ≤ 2); otherwise GREEN 25% /
   PLAZA 10% / EMPTY. Buildings can merge into spans up to 3×3 lots
   with a massing profile (straight / setback / podium+tower /
   stepped), resolved identically from any lot — a building decision
   never depends on which chunk generation encountered the lot.

The output (`ChunkData`) is a 16×16 lot-class byte grid, the building
list, and 17×17 corner heights; its `serialize()` is the canonical
determinism string. Nature scatter is a sibling pure function:
hash-of-world-coordinates placement (borders continuous by
construction), density falloff near settlements, grove cells,
per-chunk caps, slope avoidance, and no collision (the owner's
ruling).

## Streaming, the WorldCache, and cold starts

**WorldStreamer** keeps chunks only near the player: the terrain ring
radius is the player's "Chunk load distance" setting (default/min 1,
max 8; the unload ring is load+2). Terrain assembly is capped at **1
chunk per streaming step**; the detail pass (buildings within radius
3 + scatter) runs under a per-step *time* budget (4 ms; 2 ms on a
terrain-assembly step). Generation never runs on the main thread in
the normal path: cache-first, else dispatched to the WorkerThreadPool
(window of 4; slots are read only after `is_task_completed`). Two
bounded synchronous fallbacks exist: the **edge-force** rule (the
player within 16 m of an unbuilt chunk border → generate in-frame,
max 1/step) and a watchdog that declares a chunk wedged after 5 s
unhealthy and recovers with exponential backoff capped at 60 s.
Presentation: one terrain mesh per chunk plus one MultiMesh of unit
boxes per chunk for buildings, with hash-derived per-building and
per-floor facade colors.

**WorldCache** is a purely local, disposable disk cache under
`user://world_cache/` — one binary file per chunk. It caches exactly
the pure generators' outputs (chunk data and scatter). Reads are
strictly validated: cache version (currently **3**), seed ==
WORLD_SEED, coordinates match, field shapes exact; any mismatch is a
miss and regenerates. "Deleting the whole directory is always safe";
nothing is synced or saved to a slot. Measured case in the header:
generation 42–62 ms vs ~0.05 ms cache roundtrip.

**A cold cache is correct but hitchy** — every chunk pays full
generation as the player approaches, softened by the worker pool, the
assembly cap, and the edge-force rule. Two systems exist specifically
to hide cold starts:

- **CacheWarmer** — during Act 1 (while the player cannot yet see the
  world) it pre-generates the home disc (radius 3 chunks), each
  initial-ring city's disc, and the home→city rail corridors into the
  local cache. Its target set is derived once from the game's own
  functions; generation runs on the worker pool, cache writes on the
  main thread only; it stops the moment the reveal fires, and "there
  is no correctness dependency on completion."
- **The world entry gate** — on entering the world scene, a fresh
  joiner first pulls the reveal/Act 2 snapshot from the server; the
  entry gate then holds a black fade until the inner chunk ring is
  fully built — but the gate is **deadline-bounded at 3.0 s**
  (`GATE_BOUND_S`) and force-opens when the deadline passes,
  regardless of ring state. On a cold cache the ring may not finish
  in 3 s, so the gate opens onto a partially-built ring and the
  remaining chunks stream in live. (The reveal's own ring bound
  behaves the same way.) Verification of world spawn/continue
  behavior must therefore always include the cold-cache case — a
  known standing rule of the project.

Each peer's world scene is its own — its own streamer focused on its
own player, no server arbitration.

## Buildings: shells, interiors, clearing, leaderboards

**Shells.** `BuildingGen.plan_for(...)` is a pure planner: given
(seed, anchor lot, floors, style, span, massing) it emits box pieces —
perimeter walls per floor, floor plates, partitions with door gaps,
stair treads — every choice hash-derived. Guarantees: exactly **one**
ground-floor exterior door (the wall is built as segments around the
gap); every intermediate plate is decomposed around the stairwell
opening; floor pitch 3.0 m, so silhouette height = floors × 3.0.
Interiors follow each floor's actual footprint under the massing
profile.

**Playable selection.** Not every shell is enterable: a pure hash
roll whose probability scales with density — ~0.5 at the fringe,
~0.2 at a dense core. Hard rule: a village's anchor building (nearest
the village center) is **always** playable, so a village never rolls
zero playable. Non-playable buildings are honest solid shells with
no door.

**Floors.** `FloorGen` synthesizes each interior floor
deterministically from the building record + floor index + danger
index — a floor is never replicated; every peer synthesizes the same
theme + seed. The parity contract: interior floor count == the
shell's `floors` field, always. The home building is the one authored
exception: its six floors *are* the Act 1 themes in order. Other
floors get a synthesized theme: grid 24–96 from span/style/massing,
mob mix and boss (top floor only) from the danger band, palette from
district kind and an elemental family lean. **Act 2 danger is one
number: `danger_index() == buildings_cleared`.**

**Travel inside buildings is transfer-based, not walkable stairs:**
each floor gets an elevator cab + stair doors + (ground floor) a
street exit at fixed offsets from the spawn anchor. The access rule
is mechanical: vertical travel stops at the lowest uncleared floor —
you may enter any cleared floor plus the frontier floor, nothing
above it. All transfers move the whole party together.

**Clearing.** When a floor's waves+keys complete, the server stamps
the ledger bit on every peer; when the mask completes the building,
`buildings_cleared` increments **exactly once**, and the run save is
rewritten on *every* floor clear. A cleared floor can be replayed,
but a replay pays consumables + XP only, no gear.

**Leaderboard hooks.** A *continuous-visit* clear attempt is timed
server-side (street entry → all floors cleared → never left); the
attempt mask is separate from the progression ledger — "the ledger
is progression, the attempt is the race." On completion, **every
peer posts the server-authored time under its own Steam account**
(per-building board + aggregate fastest board; details carry floors,
party size, the danger index read *before* this clear's increment,
and the layout version). Sibling boards ride the same spine:
most-buildings-cleared and fastest boss kill. No Steam → uploads
silently no-op; the local toast still shows.

## The Director vs authored content

A naming warning for readers: there are three "director" files.
`ai_director.gd` is wave composition (above).
`scripts/dungeon/vault_director.gd` ("VaultDirector") is **not** the
AI Director — it is the Mason's Vault mechanism brain
(server-authoritative puzzle state, discrete-change RPCs only). Both
cite a third precedent, the FishingDirector. Designed (player-authored)
floors and how the Director composes on them are covered in
[08-level-designer-and-workshop.md](08-level-designer-and-workshop.md).

## Stations, hubs, docks, fishing, farming (dungeon context)

Every Act 1 arena has a **station annex**: a deterministic roofed hall
shell attached to the arena's north wall (placement derived from the
level seed, rebuilt identically by every peer). The `Station` node
inside contributes the vendor stall (stock server-picked fresh each
visit), heal pad, bounty board, relic vault, and the departure
vehicle, and emits `departure_resolved`; the dungeon performs the
hop. Since issue #281 the Act 1 train/departure board is gone — **the
elevator cab is the only vehicle**: it implements the train interior's
exact boarding contract (passenger statics, server ride clock, state
pull, skip) with a fixed identical interior and a ~8 s ride. Act 2
keeps the real train (see
[07-act2-and-the-train.md](07-act2-and-the-train.md)). The server
generates the run's 3 bounties from the level seed at level start, so
every peer sees the same set.

Theme-gated dungeon content, all built by the dungeon from layout
data: **fishing** (ponds/piers on flagged themes, run by a
FishingDirector child), **farming** (farm plots whose state machine
runs untilled→tilled→planted→growing→harvestable, with growth ticks
**per wave cleared, never real time**, and server-authoritative
claims/ledgers), and the **dock merchant/economy** on Misty Docks
(farm cash is an inventory item; server ledgers mirror grants/spends
per peer). The Mason's Vault content is built from an authored
chamber chain.

## The day cycle

Act 2 only: `world_time` is accumulated Act 2 play time
(server-advanced, persisted in the run save, re-saved every 30 s
while in a building). **All presentation is a pure function of
world_time**, derived locally per peer: a keyframed dawn/day/dusk/
night cycle over the same sky/sun/fog parameters themes carry. Day
length is 600 s (marked TUNING PLACEHOLDER); entry starts at bright
morning; nights are moonlit (sun/ambient floored, never full dark).
Act 1 levels have no day cycle — each theme carries a fixed
environment.
