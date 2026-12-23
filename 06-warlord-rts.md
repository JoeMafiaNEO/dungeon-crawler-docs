# 6. Warlord — the RTS layer

An AoE4-style real-time strategy layer living inside the first-person
dungeon crawler, in two products that share one baseplate
(`scripts/rts/`, ~15,700 lines):

- **Warlord's Domain** — an RTS floor inside the dungeon run (the
  dungeon is the match host).
- **Standalone Warlord** — a standalone RTS match mode (custom maps,
  lobby slot table, results screen). It never calls into
  `dungeon.gd`; the RTS stack finds its host through
  `RTSManager.match_host`, falling back to the `"dungeon"` group when
  unset.

Everything is **server-authoritative**: the host simulates HP,
production, and the economy; clients render replicas. Entities get
server-allocated deterministic IDs and names (`RTSUnit_<id>`,
`RTSBuilding_<id>`, `RTSNode_<id>`) so RPC paths match on every peer.
Army transforms sync in batches at ~8 Hz, replacing per-unit RPCs.
**All balance numbers live in one file, `scripts/rts/rts_tuning.cfg`**,
read lazily with baked-in code defaults as fallback for any missing
key. (With two documented exceptions — see
[10-findings.md](10-findings.md): the unit stat table's 10× scale
split, and tiered-AI values that live in code.)

## How RTS mode is entered

**Warlord's Domain (in-run).** Warlord is the closing floor of the
Act 1 axis (danger tier 4); every 3rd cycle the warlord slot is
replaced by the Apex Arena boss floor instead. The floor is a pure
RTS battle: "No waves, no keys." Setup creates the `RTSManager`,
registers one faction per player (faction = player; civilization is
**class-mapped**, §6), spawns each base (Town Hall + 3 villagers), a
river running north–south with one dock per faction, and scattered
resource nodes. Map grid is 48/72/96/96 for 1/2/3/4+ players.

**AI opponents exist in solo only** — the owner's 2026-10-17 ruling:
no AI in multiplayer RTS at any headcount. Solo gets 1 AI warlord, or
2 once the run's loop index ≥ 2. Winning the floor fires the level
objective — this is the clear that unlocks the Act 2 reveal.
Continued runs pre-register all roster factions; a no-show's faction
stands registered and reclaimable, driven by AI only in solo.

**Standalone Warlord.** The main-menu carousel enters the standard
host flow with `host_mode = "warlord"`. The host picks a map
(Standard, or a custom `user://maps/` map) and fills the **slot
table**: each slot is `{type: "human"|"ai"|"closed", difficulty:
tier name, team: 0-4}`. At launch: Human slots claim joined peers in
join order (host first); an unclaimed Human slot registers
**driverless** (a real faction, no AI — a late joiner can reclaim
it); each AI slot spawns one `AIWarlord` stamped with the slot's
difficulty and a **random civ of the 4**; closed slots register
nothing. Humans then pick their civ on the CivSelect screen — in
standalone the civ pick is a free pick, not class-derived.

A **map editor** ships in the client: paint terrain tiers/ramps/
ponds/nodes/starts into the JSON map format (sizes 160 or 220 m),
validated live by the same validator the host uses, saved to
`user://maps/`, and playtestable as a solo skirmish that returns to
the editor.

## The two control modes

A player in Warlord's Domain is simultaneously an FPS character and a
faction commander; their character keeps fighting (FPS attacks damage
enemy-faction RTS units/buildings).

1. **FPS direct control + in-person commanding.** The Command special
   ability (granted only in the warlord domain) toggles command
   mode. The mouse **stays captured**; you command by camera-centre
   aim: attack-click selects, alt-click orders, E interacts with a
   friendly building within 4 m to open its train menu, B places
   buildings via a ghost. Pad equivalents route through the same
   sites.
2. **Top-down command view.** The `command_view` action (Tab / pad
   R3) toggles an `RTSCamera`: left-click/drag-box select, right-click
   order, pan/zoom, building placement ghost, the adaptive **radial
   menu**, control groups 1–9, rally points. On pad, the right stick
   drives a virtual cursor through the same ground projection, A
   selects, X orders, RB opens the orders radial, LB the
   control-group wheel, held shoulders act as Shift. In standalone
   matches there is no FPS player: the camera starts active at map
   centre.

Supporting tech: a spatial hash for neighbour queries, adaptive
squads, and a MultiMesh unit renderer — one draw call per unit type.
Idle units go dormant with staggered aggro scans.

## Resources and economy

- Four resources: **wood, food, gold, stone**. Start: 200/200/100/100
  plus civ start bonuses.
- **Gathering:** villagers work depletable nodes at `gather_rate`
  8/s × the gather multiplier, per 1 s tick. When a node depletes,
  the villager auto-retargets the nearest node of the same resource,
  else idles; nodes respawn on a timer.
- **The gather multiplier funnel** — age bonus [1.0, 1.25, 1.5] × civ
  gather mult × Ley Lines tech ×1.25 × AI difficulty handicap. Node
  gathering and farm yield both flow through it.
- **Ages:** Settlement → Fortress → Empire. Age-ups cost 300w/300f/
  100s, then 600w/600f/400g/300s; population caps 30/45/60.
- **Trade carts** loop between your market and a target market,
  paying gold = max(20, one-way distance / 2) per delivery.
- **Fishing ships** passively yield 5 food / 2 s; ships move 1.5×
  faster on water.
- **Population** counts every unit of the faction, villagers
  included.
- Map economy: per resource per faction, 8 (+2/cycle) nodes scattered
  in the 14–42 m band, a contested centre ring of 12 gold/stone nodes
  at 4–12 m, and a guaranteed starting cluster per base (6 wood /
  4 food / 3 gold / 2 stone at 8–14 m).

## Buildings and production

17 building types. Headline stats: Town Hall 15000 HP (400w/200s),
House 3000 (300w), Barracks 6000 (150w), Archery Range 6000 (150w),
Market 5000 (200w/50s), Siege Workshop 7000 (250w/150s), Monastery
7000 (200w/100g/100s), Dock 5000 (200w), Tower 8000 (100s).
Civ-unique buildings and farms are in §6/§9.

- **Construction:** 20 s of villager channeling; cost charged up
  front; stalled sites get builders reassigned or refunded (host
  tick).
- **Production map:** Town Hall trains villager/knight/spellblade/
  scout cavalry/lancer/engineer; Barracks the infantry line; Archery
  Range the ranged line; Market trade carts; Siege Workshop
  catapult/ram/ballista/trebuchet/siege tower; Monastery monk/medic/
  battle mage; Dock the four ships. Hideout also produces
  ranger/berserker; Spire mirrors Monastery.
- **Queue rules:** payment up front, max queue 5, a repeat/loop queue
  toggle with owner-only queue sync, rally points per building.
  Gates, all enforced at queue time: the **civ gate** (a civ's unique
  replaces its base slot — e.g. Iron Vanguard cannot train spearmen,
  only legionaries) and **age gates** (knight/spellblade/berserker/
  crossbowman/ballista/lancer/medic/standard bearer/siege tower/fire
  ship/battle mage need Fortress; trebuchet needs Empire).
- **Towers** are static artillery: range 12 m, damage 8, cooldown
  1.5 s, firing tower projectiles (§10).
- **Destroyed-building refund:** 50% of the head cost is refunded on
  destruction (issue #311).

## The unit roster — 32 types

The stat table defines **32 unit types**. (An older studio record
says "17 troop types"; it no longer matches the shipped table — see
findings.) Live stats come from `rts_tuning.cfg` (e.g. villager
40 HP/3 dmg, spearman 80/8, knight 140/14, trebuchet 100 HP/50
dmg/range 22, golem-engineer 220/12). Train times run 8–30 s.

- **Base set (10):** villager, spearman, archer, knight, trade cart,
  catapult, ram, monk, fishing ship, war galley.
- **Civ uniques (4, #297):** legionary, ranger, spellblade,
  golem-engineer.
- **Expansion set (18, #298):** swordsman, pikeman, berserker,
  crossbowman, javelin thrower, ballista, scout cavalry, lancer,
  medic, standard bearer, engineer, trebuchet, siege tower,
  transport ship, fire ship, war hound, battle mage.

**Classes:** infantry / ranged / cavalry / siege / support / economic
/ naval. **Counter vocabulary:** pikeman ×2.5 vs cavalry, ballista
×2.0 vs cavalry/siege, lancer ×1.8 vs ranged/support, war hound ×1.5
vs villagers/ranged, fire ship ×2.0 vs naval, swordsman ×1.2 vs
infantry, javelin ×1.3 vs infantry; berserkers frenzy ×1.5 damage
below 50% HP. **Siege vs buildings:** catapult ×3, ram ×4 (ram only
×0.25 vs units).

**Special mechanics:** Legionary shield-wall ×0.6 damage from the
front; crossbowman bolts ignore half of any damage reduction;
spellblade/battle-mage splash burst — every 5 s, enemies within
2.5 m of the target take 50%; standard bearer aura +15% damage to
friendlies within 6 m; ranger stealth near a Hideout; Spire aura
+3 range for nearby casters. **Support:** the monk converts an enemy
unit after a 5 s channel within 6 m; the medic heals 10 HP/s within
4.5 m, auto-scans every 0.5 s for the most-wounded friendly within
9 m, cannot self-heal, never auto-attacks; the engineer repairs
buildings and is the universal support type. **Carriers:** siege
tower (cargo 6) and transport ship (cargo 8) board/disembark units.
Orders are RPC'd per unit with an ownership check; shift-queueing is
supported in the camera layer.

## Civilizations (4)

Defined in `civ_data.gd`. In the dungeon, civ is **derived from the
player's RPG class**: Warrior → Iron Vanguard, Rogue → Shadow
Covenant, Mage → Arcane Dominion, **any other class → Architects'
Guild**. In standalone, civ is a free pick; AI civs are random.

| Civ | Identity (cfg mults) | Unique unit (replaces) | Unique building | Farm |
|---|---|---|---|---|
| Iron Vanguard | spearman HP ×1.3, dmg ×1.15, train ×0.8, Town Hall HP ×1.5 | Legionary (spearman) | Bastion | Legion Fields |
| Shadow Covenant | archer dmg ×1.25, range ×1.1, move ×1.15, gather ×1.1 | Ranger (archer) | Hideout | Bloodroot Hollow |
| Arcane Dominion | age cost ×0.7, knight dmg ×1.3, HP ×1.15, +100w/f/g start | Spellblade (knight) | Spire | Aether Orchard |
| Architects' Guild | building cost ×0.8, build speed ×1.5, tower dmg ×1.3, siege dmg ×1.25, +100 stone | Golem-Engineer (spearman) | Guild Hall | Granary Engine |

- **Doubled types (#298):** Shadow Covenant also unlocks berserker,
  Arcane Dominion battle mage, as a second civ-gated menu type.
- **Techs:** 2 per civ, one-time purchases researched in the unique
  building: Drill Yards (train −20%), Fortified Halls (buildings
  +25% HP — also applied to fresh buildings), Night Roads (move
  +15%), Poisoned Tips (archers/rangers poison), Ley Lines (gather
  +25%), Aether Forges (knights/spellblades +20% dmg), Master Masons
  (build +50%), Siegeworks (siege/golems/towers +30%).
- **Radial training:** the command radial is cursor-anchored and
  context-derived; building slices are read **directly from the
  production table** since #310, so civ uniques appear automatically.
  Since #316, slice labels render on dark pills **outside** the wheel
  at full 9-slice counts.

One asymmetry worth knowing: dungeon solo AI civs are drawn from
warrior/rogue/mage classes only, so the Architects' Guild never
appears as a dungeon AI opponent; standalone AI picks from all 4
civs. See findings.

## The AI Warlord

`ai_warlord.gd` is a server-side state machine thinking on an
interval: assign idle villagers → staff farms if food-constrained →
idle engineers repair → train villagers to target → age up → ensure
production buildings → research civ techs → train army to target →
attack at Fortress+ when army ≥ target × threshold. Army compositions
are per-civ pick lists that grow with age.

**Difficulty tiers (#315 P2)** — stamped per instance from the
standalone slot table; **dungeon solo AI is never stamped and stays
NORMAL**:

| Tier | Think | Villager target | Army target (per age) | Attack threshold | Age-up gate | Econ mult |
|---|---|---|---|---|---|---|
| EASY | 6.0 s | 8 | 6/10/16 | 0.9 | 10 | ×0.75 |
| NORMAL | 3.0 s | 12 | 10/16/24 | 0.7 | 8 | ×1.00 |
| HARD | 2.0 s | 14 | 12/20/30 | 0.6 | 8 | ×1.15 |
| EXTREME | 1.0 s | 16 | 14/24/36 | 0.5 | 6 | ×1.30 |

Design rules: at NORMAL the accessors run the **exact legacy cfg
path** — a NORMAL AI is bit-for-bit the pre-tier AI; other tiers read
the literal table, with civ modifiers stacked on top as deltas. The
econ handicap is registered on the manager and rides the single
gather funnel, so it scales node gathering and farm yield alike.
**Plan variants:** EASY drops the siege workshop entirely and builds
the monastery last; HARD/EXTREME add a standing house-building rule;
EXTREME additionally fields builder crews of up to 3 drafted from
busy villagers. Civ deltas: Vanguard fields 2 fewer villagers, +4
army, attacks at a 0.5 threshold (NORMAL); Dominion fields 14
villagers and ages up without the villager gate.

## Matches — flow, break vote, results

- **Elimination** is total, not Town-Hall-based: a faction dies when
  it has **no standing buildings AND no living units**. The match
  ends when every surviving faction shares one **effective team**;
  winner = first surviving faction. Teams 1–4 are shared keys; team
  0 (FFA) maps each faction to its own key, reducing exactly to
  last-faction-standing. A mutual wipe with zero survivors is a
  **draw** — results carry winner −1, "never an invented winner."
  Surviving teammates of the winner place 1st as co-winners.
- In the dungeon loop there are no teams (all FFA) and the winner
  simply completes the floor objective.
- **"Take a Break" vote (#271)** — standalone matches only: any human
  may call a vote; **strict majority of the HUMAN players** —
  needed = floor(humans/2)+1 yes votes; AI factions never vote. The
  caller's own vote is an automatic yes. On a pass the whole match
  freezes on every peer; **only the vote-caller may end the break**;
  if the caller disconnects, the server ends it. Single-human
  matches pause/unpause freely with no vote. Departed voters are
  cleaned out of the tally (the pattern the ASCEND vote later
  reused).
- **Results:** the host computes per-faction stats (units
  trained/killed/lost, buildings built/destroyed/lost, resources
  gathered, age timings, peak population/military) plus a
  chronological timeline (first blood, town-hall falls,
  eliminations) and broadcasts it; every peer opens the
  fit-to-screen results screen. Teardown offers Return to Lobby /
  Quit to Menu (Return to Editor in playtest mode).

## Seasons — the 8-minute event cycle

A **server-side** scheduler, started with the level in both hosts,
rotating every 480 s with a 30 s warning banner: **Gold Rush →
Plague → Mercenary Raid**.

- **Gold Rush:** 6 extra gold nodes (500 each) spawn at the contested
  centre ring.
- **Plague:** 60 s of 5 dmg/s to **all units, never structures**. Two
  shelters: a unit inside a completed same-faction **monastery
  sanctuary** takes no plague damage at all (combat damage
  untouched); the monastery also **heals 1.5 HP/s — plague-only,
  units only, 9.0 m, non-stacking** (a green pulsing ring).
  Separately, the **Bastion garrison aura**: any friendly unit within
  6.0 m of a completed Bastion takes ×0.7 damage from *all* sources —
  at 5 dps plague that is the 3.5/s figure in the studio record.
- **Mercenary Raid:** 8 hostile spearmen (a deliberately
  unregistered faction — no elimination/population/HUD presence)
  spawn at the map edge and attack the faction nearest the centre.
  (The raid unit type is a cfg key that the code does not actually
  read — see findings.)

## Farming (#305)

One farm per civ (§6), a soft raidable target at 4000 HP. Villagers
are **posted** to a farm — max **3 per farm**; a posting holds a
non-idle order slot, so neither the AI's gather assignment nor idle
sweeps can pull a posted villager off. Yield runs on a 5 s cycle,
deposited straight to the stockpile (no carry trip): per posted
worker, `rate × gather mult × 5 s` of food; with no workers posted
there is no harvest and the cycle waits.

- **Legion Fields:** flat 6.0/s per worker.
- **Bloodroot Hollow:** burst cycle 2/2/18 per cycle (22 per 3 cycles
  ≈ 7.33/s average); glows red while the burst cycle is current.
  (The farming spec's "8/s" figure for this farm was an arithmetic
  error in the spec; the shipped burst table governs.)
- **Aether Orchard:** 4/6/9 per second by age — the base table itself
  scales; the gather mult still applies on top. Fruit brightens
  violet with age.
- **Granary Engine:** flat 7.0/s per worker; costs stone (150w/100s)
  where the others cost wood/gold mixes.

Farms use modelled 3D assets with code-driven motion (the Granary
waterwheel, Orchard canopy sway) and replicated ripe/age glow. If a
farm is destroyed, its posted workers simply idle where they stand —
no auto-repost. The AI staffs farms when food-constrained.

## Hit effects and projectiles (#307)

**Hit FX (receiver-side):** every real-attacker hit RPCs `hit_fx` to
the victim, which flashes in a per-kind palette and spawns a floating
damage number. Palette (cfg-tunable): melee gold, ranged pale gold,
siege orange, spell purple, tower pale yellow, death gray-green;
flash 0.15 s; budget cap 24 effects/frame. Plague ticks and DoT ticks
show **no** FX — only real attacker hits do.

**Projectiles replace instant-hit for ranged:** the server spawns the
shot; it flies on every peer **homing on the target's live
position**; only the server resolves damage on arrival, recomputed
from the attacker's live state (a fire-moment snapshot only if the
attacker died mid-flight). Kinds: arrow (archer/ranger), bolt
(crossbowman), javelin, mage bolt (battle mage), siege bolt
(ballista, straight), siege shell (catapult/trebuchet, **arcing**),
naval (war galley/fire ship); towers fire tower shots; melee stays
instant. Speeds 11–16 m/s by kind, life cap 3 s. Live-projectile cap
128 — past it the oldest in-flight shot fizzles silently.
