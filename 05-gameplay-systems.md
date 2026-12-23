# 5. Gameplay systems

The gameplay core is one very large script —
`scripts/player/player.gd` (~8,900 lines) — plus data resources under
`data/` and pure-static systems in `scripts/items/`,
`scripts/progression/`, and `scripts/mobs/`.

## Classes

Classes are data: `ClassData` resources instantiated as four `.tres`
files in `data/classes/`. A class is exactly: base health / damage /
move speed / attack cooldown / attack range, a starting weapon id,
sprite frames, and a tint. There is no per-class passive in the data —
class identity beyond stats comes from the hardcoded ability lists
and the Deep Tree branches.

| Class | HP | Dmg | Speed | Atk CD | Range | Start weapon | Flavor |
|---|---|---|---|---|---|---|---|
| Warrior | 120 | 14 | 5.5 | 0.50s | 2.8 | rusty_sword | "Tanky melee bruiser" |
| Rogue | 85 | 10 | 6.6 | 0.32s | 2.4 | worn_dagger | "Fast striker… can't take a punch" |
| Mage | 75 | 19 | 4.6 | 0.85s | 3.4 | apprentice_staff | "Heavy hitter with long reach" |
| Architect | 100 | 12 | 5.2 | 0.60s | 2.5 | rusty_sword | "Secret builder: raises walls, turrets and traps" |

Basic attacks diverge by class: warrior/rogue swing melee; **the mage
has no melee — its attack button casts the currently selected
spell**; **the Architect has no basic attack at all — its attack
places/casts the selected structure** ("the turret is the level-1
damage"). The Architect also carries two class tools (field wrench,
forge hammer), re-granted whenever a restore finds one missing.

**Class switching** is solo-only, in-run, and a soft reset: level→1,
XP/stat points/affinity/specialization cleared, class-restricted gear
auto-unequipped — but the incoming class's earned family collection
is restored from the profile.

Effective stats are always **recomputed, never stored
incrementally**:

```
max_hp  = class.base_health + (level-1)*15 + bonus_health + gear flats + tree "health"   then × health mults × milestone
damage  = class.base_damage + (level-1)*2  + bonus_damage + gear flats + tree "damage"   then × damage mults × milestone
speed   = class.base_move_speed + bonus_speed + gear flats + tree "speed"                 then × speed mult
```

`bonus_*` are the stat-point spends: **+3 points per level-up**,
spendable on damage / health / speed / aura (mage-only) / attack
speed.

## Items — the handmade model

`ItemData` is the handmade item resource; `ItemDB` loads every
`.tres` under `data/items` into an id→item map at startup (54 items).
An item has:

- **Slot:** WEAPON / ARMOR / TRINKET / TOOL — plus consumables, which
  are not gear.
- **Rarity:** COMMON, UNCOMMON, RARE, EPIC, LEGENDARY
  (gray/green/blue/purple/orange).
- **Bonuses:** flat damage/health/speed and multiplicative
  damage/health/speed/xp multipliers, granted **only while equipped**.
- **Flags:** class equip restrictions (anyone may *carry*),
  consumable effects (heals, timed or wave-counted buffs, weapon
  upgrade kits: +2.0 damage per level, cap 5), supermarket loot /
  sell value (the grocery-run cash economy), dock goods (the
  fishing/farming economy, deliberately balance-isolated from run
  gold), achievement-gated drops, starting gear, and Relic Vault
  grants.

**Inventory model:** max **12 stacks**. Items never leave the
inventory list; a stack is a dict `{item, count, equipped_slot,
upgrade_level?, proc?}` and equipping just sets the stack's
`equipped_slot` marker. Invariants: at most one stack per slot; a
stack equips only into its own slot; pickups of an equipped item grow
the equipped stack; **new pickups never auto-equip** (exceptions: a
new character's starting weapon, and the old-save auto-equip
migration). In stat recomputation, flat bonuses scale ×count and
multipliers compound as `pow(mult, count)` — a stack of 5 identical
trinkets is one equipped stack read five times; the weapon stack's
upgrade level adds flat damage once per stack, not per copy.

## Items — procedural generation ("proc items", issue #284+)

A second item layer lives in `scripts/items/proc_items.gd`: pure
statics over plain dictionaries, no node state. A proc item is a
handmade base item plus a **record**: `{kind:"proc", base, rarity,
affixes[], seed, lottery, ctx}`. The record is a pure function of
(seed, base_id, rarity, ctx) — re-rolling the same inputs regenerates
the identical affixes, which is how servers validate items they never
saw generated.

- **Affix counts by rarity:** Common rolls 0–1, then 1/2/3/4 fixed
  for Uncommon→Legendary. **Value multiplier by rarity:** 0.7 / 1.0 /
  1.35 / 1.8 / 2.4.
- **Power scaling** with run progress:
  `1 + 0.05×(cycle-1) + 0.02×buildings_cleared + 0.01×(depth-1)`.
- **Affix vocabulary:** ~25 affixes organized by **hook** — `on_hit`
  (Ember burn, Frostbite slow, Lifesteal), `on_kill` (Soul Harvest
  heal, Executioner buff, Conversion — turns a nearby mob to your
  side), `on_crit` (Deadeye), `when_hit` (Thorns, Bulwark Skin),
  `on_move` (Momentum), `passive` stat channels
  (Might/Vitality/Swiftness/Fortune-luck/Greed-xp/Warding), and
  `cooldown` (Hourglass). Each affix has a value band, an elemental
  theme, a class flavor, and name fragments. **Names are generated,
  never stored**: first affix gives a prefix, second gives "of the X".
- **Lottery tier:** every roll has a luck-driven chance
  (`0.02 + 0.10×(1−e^(−luck/10))`) to be a *lottery* item — its last
  affix slot draws from a jackpot-only pool (Infinite Engine = no
  cooldowns, Stormcaller, Worldbreaker, Mirror Image, boss-theme
  Detonation/Shatter/Overcharge) at 1.5× band values. Player luck
  comes only from the Deep Tree Wayfaring line + Fortune affixes;
  luck affects nothing else.
- **Stacking:** the same affix across equipped items diminishes
  geometrically (sorted descending, weights 1, ½, ¼…); different
  affixes on multiplier channels multiply.
- **Drop profiles:** each mob/drop-table entry rolls under a profile
  (class-flavored, generic, or boss fire/frost/storm) that weights
  matching-flavor affixes ×4 with a 10% off-theme surprise rate.
  Records are created in exactly one place: server-side, in the mob
  death path.
- **Rerolling:** re-roll one affix's value, or swap it for another
  affix of the same hook; cost 25×(rarity+1) gold (swap = 3×), with a
  destruction chance that grows with how many lottery items the
  player owns (2% + 3% per lottery item, cap 60%).
- **Proc combat effects** resolve server-side from the mob damage
  path into the attacker's proc hooks: burns, slows, lifesteal,
  self-buffs; the big cascade affixes resolve through a threaded,
  frame-pumped chain system so chain kills don't recurse.

All proc magnitudes are explicitly placeholders — the file header
states the project owner owns balance; the spec pins bands, not
constants.

## Abilities, specialization, affinity, specials

**Class abilities** are a hardcoded table: each ability has a level
unlock and a hotkey. The Mage gets 6 spells (Fireball 1, Frost 3,
Chain Lightning 5, Meteor 8, Arcane Barrage 15, Blizzard 30) plus
Holy Light (below); the Warrior gets 5 placeable totems (levels
1/4/7/15/30, sharing a totem-charge economy — charges cap at 3, +1
per level-up); the Rogue gets 5 tools (Eagle Eye 1, Smoke Veil 4,
Mark 7, Shadow Step 15, Fan of Knives 30); the Architect gets 7
structures/acts. Meteor, Blizzard, and structure placements arm an
aim-preview phase before confirming. **Ability rank** scales with
character level — rank I–V at levels 1/20/40/60/80, each rank +25%
effectiveness.

**Specialization & affinity:** at level 20 the player specializes in
one unlocked skill. Only the specialized skill earns **affinity**
(from thematic events — e.g. hitting a marked target, killing while
veiled; a per-enemy 5 s anti-farm cooldown; 2× gain for the
specialized skill). Skills group into **families**: Fire, Frost,
Storm (mage); Warden, Conqueror (warrior); Shadow, Precision (rogue).
The Architect has no families. At affinity 25/50/75 the family grants
a **trait** (a passive, e.g. Kindled +10% fire damage; Brittle:
slowed enemies take +15% team-wide); at **100** it grants a
**signature skill** (Inferno, Glacial Prison, Tempest, Sanctuary
Totem, Doom Totem, Assassinate = a 300% blink-strike, Execution =
execute below 15% HP). Respec zeroes the specialized skill's affinity
and revokes its run signature; family collections (the earned-trait
book) are permanent per-class account meta. Cross-class **Combo
Finishers** detect named ability pairs via world state (totems,
marks, veils) server-side, so they work even solo after a class
switch.

**Relic Vault specials:** six condition-earned bonuses that live in
the **account profile**, outside the level curve; exactly one equips
per run. Holy Light (earn: 20 aura stat points; while equipped it
replaces the mage's 7th ability slot), Iron Resolve (earn: 3
consecutive deathless level clears; effect: Second Wind — survive
one killing blow per run at 1 HP), Greed Charm (earn: a $500
single-visit supermarket checkout), and three apex-boss relics (Boar
Hide → max-HP multiplier, Warden Sigil → cooldown multiplier, Horror
Eye → pickup multiplier). Apex bosses also force-drop a physical
relic item at 100%.

## Combat math shape

**Player → mob.** Melee: every mob within attack range and a ±0.75
rad frontal arc takes `damage × buff multipliers × tree basic-attack
mult`; the cooldown is `attack_cooldown / war-drums / attack-speed
mult`, recomputed per swing. Damage is delivered server-side — the
host applies it directly, guests RPC it to the server peer.

**There is no general crit stat or random crit chance.** Crits are
event-driven: the Rogue **Unseen** trait makes the first attack after
Smoke Veil/Shadow Step a guaranteed 2× crit, deepened by the Deadeye
proc affix. (One of the three Unseen sites disagrees with the other
two — see findings.) The Rogue's thrown dagger (charge 0→1: range
6→16 m, damage 0.6×→1.4×) and Fan of Knives apply the same Unseen 2×.

**Mob-side damage intake** (server-only) is a multiplier chain in
fixed order: frozen-prison shatter bonus → Mark +50% → True Aim +10%
vs marked/revealed → Shattered (slowed) +25% → Brittle +15% → Doom
Totem +30% → Shieldbearer frontal block ×0.1 (120° arc; flank hits
instead stagger and drop the shield for 1.5 s) → Armored variant flat
% reduction → thorns reflect (mob attackers only). It also credits
the attacker's run damage, applies knockback (zero if blocked), and
fires the attacker's proc hooks depth-guarded.

**Mob → player** damage gates in order: dead → paused/inventory-open
"breather" (a paused player's HP cannot move; per-peer, so MP keeps
running) → dash i-frames → Sanctuary immunity → Stoneskin → Reinforce
→ Rooted Ward (standing in own totem radius) → wave-buff defense
mult → when-hit proc affixes → Second Wind → death. Player status
effects are minimal: **poison** (0.5 s ticks routed through the same
damage path, so all reductions apply) and **slow**, both from variant
mobs. Timed stat buffs fold through a single multiplier function
alongside totem auras (War Horn +25% damage, Rally +30% speed).

**Mob-side statuses** are a bitmask: SLOW, STUN, BLIND, BURN (0.5 s
DoT ticks), MARK, DOOM, CONVERT, POISON — replicated to clients via a
0.15 s snapshot stream.

## Mobs — types, tiers, AI

Mob stats and drops are `MobData` resources: health, damage, speed,
attack range/cooldown, XP reward, drop chance + weighted drop table,
loot luck, bonus drops, a ranged flag with preferred range/projectile
speed, and an optional boss kit (up to 4 specials — slam / summon /
charge / seismic slam / judgment / void rift… — the 3rd/4th HP-gated
at 66%/33%), plus archetype blocks: Shieldbearer frontal block,
Splitter split-on-death, Gravewarden support aura (heals/buffs
allies).

The roster (21 resources in `data/mobs/`): slime, slime_small, bat,
goblin, archer (ranged, draw-and-loose animation-timed shots),
cultist, splitter, orc, skeleton, shieldbearer, gravewarden,
stone_sentry, dread_mirror, vault_warden, gold_cage; bosses
boss_boar / boss_horror / boss_warden; apex variants apex_boar /
apex_horror / apex_warden (apex mechanics: enrage / adds /
phaseshift).

**Tiers:** 0 regular, 1 elite, 2 champion, 3 boss. Tier is assigned
by the spawner/Director, never rolled by the variant system. Every
non-boss spawn also rolls a **variant record** from a server seed (a
pure function of seed+type+tier, regeneration-validated): HP band
±15% / damage ±10% for regulars, widening to ±35%/±25% for champions;
size 0.85–1.2×, speed 0.9–1.15×; elites get 1 rolled modifier,
champions 2 (Thorned, Swift, Venomous, Regenerating, Armored,
Volatile, Vampiric, Frostbound, Ember-touched, Storm-touched — each
with a nameplate prefix, tint, and mote tell). Champions on top
floors get a generated name/title. Bosses roll no bands — authored
fights.

**AI** is server-authoritative physics: retargets every 0.5 s to the
nearest player (converted mobs target hostiles instead), closes to
attack range and attacks on cooldown; ranged mobs keep preferred
range; bosses run telegraphed specials on independent cooldowns;
support auras tick every 0.5 s. Wave composition is the AI Director's
job (see [04](04-world-and-generation.md)).

**Kill rewards:** XP = `xp_reward × reward_scale` (tier × depth
danger model, min 1), paid to the killer only. Drops roll
`1 + bonus_drops` times against `drop_chance × host_loot_mult`,
weighted by entry weight × rarity luck weight (luck shifts toward
rarer). Filters: potions only in the village theme, meta-locked items
only if account-unlocked, replayed floors pay consumables only.
Elites/bosses additionally roll meta-unlock and masterwork-kit drops
(10% elite / 25% boss).

## XP, levels, milestones, ASCEND

**XP curve:** XP to next level = `int(25 × level^1.4)`, recomputed
per level-up. Gain is multiplied by gear/tree XP multipliers and the
ascension multiplier, then truncated to int. Each level-up: **+3 stat
points**, a full stat recalc, and an ability-unlock refresh.
**Milestones** multiply damage AND max HP at levels 25/50/75/100 by
×1.10/×1.10/×1.15/×1.25 (cumulative ≈ ×1.73 at 100). There is **no
level cap in code** — ability rank caps at V (level 80) and
milestones stop at 100, but levels, and the +15 HP / +2 damage per
level, continue indefinitely.

**ASCEND** (prestige, issue #312) is a permanent **account-profile**
counter. Each ascension gives **+5% XP, capped at +50%**
(`1.0 + 0.05 × min(count, 10)`), applied on every peer for their own
profile. Execution is validate → increment → wipe, in that order:
solo/MP clear **only that run slot**; LAN is eligible but clears no
file (LAN runs hold no slot file); Warlord matches refuse outright.
Per the owner's 2026-12-13 clarification, the wipe deliberately does
**not** touch the portable character build record — build, Deep Tree,
family collections, and vault specials all survive, and the fresh run
ports the build back in at spawn. In multiplayer, execution follows a
unanimous living-players vote (see
[03](03-multiplayer-networking.md)).

## The Deep Tree — the infinite procedural skill tree

`scripts/progression/deep_tree.gd` (~1,400 lines, pure statics, no
autoloads, no RNG state). The tree is **generated, not stored**: every
node is a deterministic function of (seed, class) via splitmix64
integer hash streams (12 named streams: width, archetype, target,
magnitude, name, look, capstone kind…). Node ids pack
`(branch << 40) | (ring << 4) | index`; id 0 is the CORE. Rings extend
outward indefinitely; ring width rolls 1–3 nodes; every 8th ring,
adjacent branches' spines bridge as mutual parents. Node archetypes
roll by ring band — stat / modifier / behavior / capstone (capstones
only deep) — with magnitudes growing `5 × floor(log2(1+ring))`% per
ring step.

- **Branches:** branch 0 **Wayfaring** is universal (targets: basic
  attack, Holy Light, XP, luck); each class adds its family branches —
  mage Fire/Frost/Storm, warrior Warden/Conqueror, rogue
  Shadow/Precision, architect Engineering/Forge (architect branches
  have no affinity family).
- **Currency is affinity itself.** A branch's wallet = Σ lifetime
  affinity earned in that branch's skills − Σ costs of owned nodes in
  it; Wayfaring's wallet sums lifetime across ALL skills. Costs by
  archetype: stat 10, modifier 16, behavior 24, capstone 60, growing
  ~×1.22 per ring. Lifetime affinity is unclamped and never spent
  down — spending only deducts via the owned-set sum, so
  respec/refunds are structural.
- **Unlock gates:** Wayfaring at character level 20; family branches
  when that family's signature is earned (affinity 100); architect
  branches at 100 lifetime affinity in any architect skill.
- **Effects:** one pure aggregate function folds owned nodes into stat
  steps, per-skill damage/cooldown %, behavior flags (e.g. Rooted
  Ward, Wayfarer's Edge +50% vs full-health targets, Shatterglass),
  and temporary Tempo/Adrenaline windows, with all clamps inside the
  aggregate so owner, server, and replicas agree.
- **Anti-cheat:** purchases are claims validated server-side **by
  regeneration** — the server re-derives the node, prerequisites,
  unlock, and wallet from the seed and rejects mismatches.
- **Seed:** one universal placeholder seed (`TREE_SEED = 20261025`)
  for everyone; each save stores its seed and the stored seed wins.

(The file's header still calls the tree a "prototype slice: mage +
Fire" — stale; see findings.)

## Persistence — what a run remembers

`Player.get_state()` / `apply_state()` serialize run state across
floor transitions (full heal on arrival). The consumed key list
covers: level, XP, stat points, the five `bonus_*` spends, inventory
(entries as `{id, count, slot, upgrade_level, proc?}`), run timing
and stats, supermarket cash, bounty progress, totem charges,
specialization, affinity, family collection, run signatures, tree
seed/owned, equipped special, and the deathless-streak/Second Wind
flags. **Unknown keys are not dropped:** they are stashed and merged
back on the next save, so newer-build saves round-trip losslessly
through older builds.

On top of run state sits the **character record** (issue #290): the
build subset stored once at profile level, keyed by class — see
[02-architecture-and-saves.md](02-architecture-and-saves.md).

## Downed / revive / death

- **Solo:** HP 0 → **inventory wiped**, a death screen with run stats
  (time, kills, level, cycle, damage dealt, killer name), and the
  solo run save is **cleared** — the run is over. Exception (Act 2
  ruling, #205): death inside an entered building respawns the player
  at that building's ground floor and the run continues.
- **Co-op:** HP 0 → **downed**, not dead: a 30 s bleed-out window, a
  world-space "!" marker, the death streak broken. A teammate
  channels in 3.5 m range; channeling credits a **server-owned
  revive pool** on the downed player's node (3.0 s of total credited
  channel fills it; contributions persist if a reviver drops out;
  the pool zeroes when the downed state ends). Revive restores **50%
  HP**; the revive RPC accepts only the server's validated
  completion, not bare client calls.
- **Bleed-out / real death in co-op:** inventory wiped → the dungeon
  is notified for the party-wipe check (the server clears the run on
  a wipe); otherwise the player respawns at the dungeon spawn point
  after 3 s at **full HP** with items lost.
- Death also fails the player's no-death bounty, ends any Holy Light
  beam, and disarms placement aim.
