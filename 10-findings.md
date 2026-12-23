# 10. Findings — where the code and the recorded design disagree

This chapter collects every disagreement, stale record, and internal
inconsistency found while writing this documentation set (snapshot
`6c031134`). These are **findings for the project owner**, recorded as
found — the documentation describes the code as it is, and nothing
here was silently harmonized or fixed. Grouped by area, roughly in
descending order of consequence.

## 1. The repository README describes a different, older game

`README.md` in the game repo predates most of the current game:

- It says "Install **Godot 4.4+**" — the project is Godot **4.7**.
- It says to make `steam_appid.txt` contain `480` (Spacewar, for
  dev) — the shipped constant is the real app ID **3441590**, and
  the file, when present, *overrides* it for test builds. Following
  the README literally in a test build would point it at Spacewar.
- Its controls say "**Left click / Space** — attack" — in
  `project.godot`, `attack` is LMB / joypad RT only; **Space is
  `jump`**.
- It lists 3 autoloads where 14 are registered, and its layout and
  tuning sections predate the RTS/Warlord layer, Act 2, the train,
  the level designer, and procedural items entirely. Its "Waves"
  section describes the arena prototype (5 waves, +15% per level) as
  the whole game.

This documentation set supersedes it; the README itself was left
untouched (documentation commission, docs-only).

## 2. Networking

1. **`server_id` is overloaded on LAN, against the file's own
   doctrine.** The peer-ID doctrine says `server_id` is the 64-bit
   Steam ID, for Steam API/UI only. But the LAN host sets it from
   the actual host peer, and `join_lan()` presets it to a hardcoded
   `1` under a comment claiming it "is set by the handshake (host's
   actual peer ID)" — at the moment of assignment it is a hardcoded
   1, and nothing in the LAN path re-sets it afterward. It works
   only because on LAN the two namespaces coincide numerically (host
   = peer 1). As written, the line contradicts the file's own stated
   rule.
2. **The lobby browser misreports capacity.** The match-list handler
   reports `max_players: MAX_PLAYERS` (12) for every lobby, while
   hosts actually cap at `lobby_player_cap` (default **4**) and
   publish the real cap as lobby data — which the join path never
   reads back. The browser can show "3/12" for a lobby that accepts
   4.
3. **Lobby passwords are cosmetic.** The host UI offers a password
   and the host publishes a `has_password` flag, but no join-side
   code reads the flag, prompts, or checks anything — a "passworded"
   lobby is joinable by anyone who can see it (Steam lobbies have no
   native password mechanism). Continued lobbies are documented as
   passwordless by design; fresh lobbies are the gap.
4. **Host kick silently no-ops on the default transport.**
   `kick_peer` only acts on LAN; the Steam branch is a comment ("no
   kick API in Phase 1"). Any UI affordance wired to it on Steam
   does nothing without feedback.
5. **`sync_ready_state(lobby_id, …)`'s parameter is not a lobby
   ID.** Callers pass the sender's *member* ID — Steam64 on Steam,
   peer ID on LAN — and the host keys ready state by it. The name
   invites exactly the ID-namespace confusion the peer-ID doctrine
   warns about; the sibling broadcast repeats it.
6. **A misplaced comment above `load_world`** describes clients
   loading the *station* for continued station saves; that loader is
   the separate, uncommented `load_station` RPC. Half the comment
   describes a different function.
7. **NetworkManager's file header undersells the file.** It describes
   only "Steam P2P lobby hosting/joining," but the file also
   contains the full LAN/ENet transport, the train system, the
   ASCEND vote, and continued-run re-hosting — roughly half its
   ~2,500 lines are not Steam lobby code.
8. **Guard spelling inconsistency (cosmetic).** Inside
   NetworkManager itself, the train RPC guards compare against
   `NetworkManager.server_peer_id` while the ASCEND guards in the
   same file use bare `server_peer_id`. Same value, two spellings —
   harmless, but grep-based audits of the guard pattern undercount.

## 3. Saves and profile

1. **The save header overstates the slot cap.** The file header, a
   `_slot_path` comment ("Slot is an int 0..2"), and `MAX_SLOTS := 3`
   all describe a 3-slot world, but slots have been dynamic since
   the 2026-10-11 ruling: `MAX_SLOTS` is **defined and never
   referenced anywhere** (grep-verified); the live bound is
   `MAX_DYNAMIC_SLOTS := 999` and slot discovery is a directory scan.
   The header also headlines the format contract as "(v1,
   SAVE_VERSION = 1)" before amending itself to v2 a few lines
   later; `SAVE_VERSION` is 2.
2. **A stale cloud docstring.** The comment above the cloud
   sync-down function still describes the old rule — "if the cloud
   copy exists and its saved_at is newer than local… last-write-
   wins" — which issue #243 explicitly replaced with `save_seq`
   ordering and non-destructive `.precloud` preservation. The code
   is right; the docstring describes a superseded design.
3. **The save header implies sibling keys** ("stores one run dict +
   save_version + saved_at") — in fact all three live *inside* the
   single `"run"/"data"` dictionary.
4. **`daily_run.gd`'s header claims the leaderboard is local**
   ("Steam leaderboards need App ID setup") — but `leaderboard.gd`
   is a full Steam leaderboard implementation whose daily upload
   posts to the Steam boards, and the app ID is set (3441590). The
   comment describes a state of the world that no longer exists.
5. **`test_driver_mn.gd` was not removed.** Its header says
   "Temporary functional test driver… **Removed after validation**",
   yet the file still sits in `scripts/autoload/` in this snapshot
   (with a second copy under `tests/`). It is *not* registered in
   project.godot's autoload list, so it is inert — but the "removed"
   claim is false and its presence in the autoload folder invites
   misreading.
6. **`AudioManager`'s config path reads as the volume store**
   (`user://audio.cfg`), but since issue #17 volumes live in the
   profile; `audio.cfg` survives only as a migration
   source/fallback.
7. **project.godot input overlaps (observation, likely intentional
   mode-splitting):** `inventory` and `command_view` are *both*
   bound to Tab; joypad button 8 is bound to both `ping` and
   `command_view`; buttons 9/10 serve both `cycle_ability` and the
   command actions. Nothing in project.godot documents that these
   are disambiguated by game mode/context in code.

## 4. World and generation

1. **"Never rubber-bands" vs team-damage adaptation.** The
   Director's header claims it "Never rubber-bands to player
   performance," but the dungeon's mob-HP scaling scales HP linearly
   with average team damage, "uncapped per Jesse… mob HP fully
   mirrors team damage." Both are true only with the scope split
   made explicit: the *Director's composition* doesn't adapt; the
   *dungeon's HP scaling* does. A reader of either file alone gets a
   wrong impression.
2. **Stale cycle comments.** One comment calls cycle 1 "the first
   run through the **four** themes" and another renders the loop as
   "(village->dungeon->depths)" — the theme order has **five**
   themes (supermarket and warlord added later). The code (modulo
   the order's size) is correct; the comments are leftovers.
3. **DesignedLevel's header is one phase behind.** It describes
   itself as "local files only; Workshop/UGC wiring is P3" — in this
   snapshot P3 has landed and the publisher ships in the same tree.
   The level editor's save/load section carries the same stale
   "Workshop is P3" heading.
4. **Streamer header vs CacheWarmer.** The streamer's header says "A
   chunk is generated ONLY when the target enters proximity —
   nothing here pre-generates the world." True of the streamer
   itself, but the system as a whole *does* pre-generate
   (CacheWarmer) into the disk cache during Act 1. The two headers
   read as contradictory without a cross-reference.
5. **Determinism has precise boundaries** a new reader must not
   over-generalize: the *layout* is seed-pure, but (a) wave
   composition uses the server's global RNG (fine — spawns are
   RPC'd), and (b) key-hunt spots are chosen with a randomized RNG
   server-side. ProcGen's "never iterates Dictionaries" purity rule
   is honored inside ProcGen; theme mob-mix iteration happens in a
   sorted helper, so still deterministic.
6. **The Act 2 record's shape comment is incomplete.** It lists a
   subset of the keys the record function actually writes (it omits
   the train cities, floor key/index, floor masks/counts, and the
   world-context positions). Not wrong about the keys it lists;
   incomplete.
7. **A naming trap:** `scenes/levels/pregen/bake_manifest.json` is
   the #138 pregenerated-arena bake manifest (theme scenes + content
   hashes) — it has nothing to do with the #313 Workshop manifest,
   which does not exist in the tree yet.

## 5. Gameplay

1. **Stale Deep Tree header.** `deep_tree.gd`'s header calls the tree
   a "prototype slice: mage + Fire", but the branch registry covers
   all four classes and all 10 branches are populated. The header
   predates the later slices; the code is authoritative.
2. **Unseen crit deepening is inconsistent.** Melee and Fan of
   Knives fold the Deadeye affix into the Unseen crit
   (`2.0 × proc_crit_bonus`), but the thrown dagger applies a flat
   `2.0` with no Deadeye fold, despite the adjacent comment "Unseen
   crit applies." One of the three sites disagrees with the other
   two.
3. **The proc-item rarity-count table misleads in isolation.** The
   count table lists Common = 1, while the roll function
   special-cases rarity 0 to a 0-or-1 roll. The header comment does
   explain, so behavior matches the comment — but the constant alone
   states the wrong value.
4. **Holy Light's "unlock: 999"** in the ability table reads as a
   level gate that can never trip; the actual gate is the aura-earn
   + equipped-special check elsewhere. Working as designed, but the
   table entry is not self-explanatory.
5. **No plague system exists in player/mob code.** A repo-wide grep
   of the player and mob scripts for "plague" returns nothing;
   player-side status effects are only the variant-applied
   poison/slow. The Plague is a Warlord season event (see
   [06](06-warlord-rts.md)); documentation should not attribute one
   to the player systems.
6. **Balance authority note (not a contradiction):** proc-item
   magnitudes, mob-variant bands, and Deep Tree costs/magnitudes are
   all self-labeled PLACEHOLDER in their file headers — the
   structures/formulas are the shipped design; the numbers are the
   owner's pending tuning calls.

## 6. Warlord / RTS

1. **Unit stat scale split (the big one).** The unit script's
   `BASE_STATS` table carries HP/damage at **10× live scale**
   (villager 400 HP), while `rts_tuning.cfg`'s unit-stats section is
   the live scale (villager 40 HP) and wins at runtime. The cfg
   admits it in a comment, and the script's own comments say "cfg
   carries the live scale" — but anyone reading the script alone (or
   a fixture that bypasses the cfg) gets stats wrong by 10×.
   Building HP has **no** such split (the building table matches cfg
   scale), so the two tables look alike and aren't.
2. **The Mercenary Raid unit type is not actually configurable.**
   The cfg defines `seasons.raid_unit_type = "spearman"`, but the
   season manager hardcodes the string with the comment "Config:
   seasons.raid_unit_type (string getter TBD)". Editing the cfg key
   does nothing; the tuning reader has no string getter at all.
3. **The cfg's [ai] section only governs NORMAL.** At EASY/HARD/
   EXTREME the AI ignores the cfg's AI targets/thresholds for the
   literal tables in `ai_warlord.gd` (civ deltas still read cfg).
   The cfg header's promise that "anything you change here takes
   effect" is false for tiered AI.
4. **A dead branch in the population count.** `get_population` has
   an if/elif on `unit_type != "villager"` whose **both branches do
   `count += 1`** — the distinction is illusory; population is
   simply all units. Harmless, but the code reads as if villagers
   were special-cased.
5. **Stale/placeholder comments on live values.** The medic heal
   rate is commented "placeholder tuning" — it is the shipped rate.
   `ai_warlord.gd`'s header calls the class "solo opponent for the
   Warlord's Domain" — it also fills standalone AI slots and
   continued-run no-show seats. The resource-node header describes
   nodes as "wood (trees), food (bushes), gold (vein)" — stone nodes
   exist and are handled. The standard-bearer aura comment contains
   a literal `<redacted>` placeholder token in the source.
6. **Roster count drift.** A studio record says "17 troop types";
   the shipped stat table defines **32** unit types after the #297
   uniques and #298 expansion. No clean subset of the current table
   equals 17. (The record, not the code, is what needs correcting.)
7. **Dungeon AI never plays Architects' Guild.** Dungeon solo AI
   civs are drawn from classes warrior/rogue/mage only, so the
   Architect civ (and Golem-Engineers) never appears in Warlord's
   Domain; standalone AI picks from all 4 civs. Also asymmetric:
   standalone Human slots can stand driverless; dungeon multiplayer
   factions cannot have AI at all (by the owner's no-AI-in-MP
   ruling).
8. **A documented spec divergence, resolved in code's favour.** The
   farming spec's "8/s" for Bloodroot Hollow was an arithmetic
   error; the shipped burst table (2/2/18 per cycle, ≈7.33/s
   average) governs. Recorded in the building script itself;
   repeated here so documentation quotes the code numbers, not the
   spec's.
9. **A test-shape constraint shapes production code layout.** The
   season manager notes its sanctuary check was deliberately placed
   before the plague-damage function so an older source pin (asserting
   the plague section names no RTS buildings) still holds. Behaviour
   is unaffected; the layout is not free.

## 7. Level designer / Workshop

1. **The echo query reads a key the publisher says doesn't exist.**
   `workshop_echo.gd` documents its query result as returning
   `{published_file_id, …}` and reads that key. The level
   publisher's header records the P0 finding that in the shipped
   GodotSteam binary the ID key is **`"file_id"`** and
   "`published_file_id` does not exist in the shipped binary's
   output." On that finding, the echo query path yields file_id 0
   for every result. (Echo system, issue #9 — flagged because it is
   the tree's only other Workshop consumer.)
2. **The echo flow still does what the publisher header calls a
   precedent gap.** The publisher's preview is "a REAL top-down grid
   render … (not the content binary, not a placeholder)" in reaction
   to the echo skeleton; the echo flow indeed sets the item preview
   to the content binary itself. The echo flow also ignores the
   terms-of-service flag on item update — the "silent ignore" the
   publisher was written to fix. Both remain live in the echo path.
3. **Manifest credit is spec-only so far.** The designed-level
   header says the entry credit "comes from the manifest" and the
   in-file author name is only a display fallback; with no manifest
   in the tree, the only credit actually emitted is the author name
   inside the publisher's generated description. Documentation
   should not describe manifest credit as implemented.
4. **The validator header anticipates call sites that don't exist
   yet.** It says validation runs at "editor gate, harvest,
   floor-entry on host + every client." In this tree the actual call
   sites are: editor, publish gate, test-play gate, save gate, the
   local loader, and the dungeon's consumption re-validation. There
   is no harvest call site, and floor-entry validation happens only
   where a pending design is consumed.
5. **Version-pin consumption:** the validator supports an
   expected-hash pin, but no caller in the tree passes one (no
   manifest exists to pin against).
6. **The train network header's stale paragraph — self-flagged, not
   silent.** It states the original #244 edge rule (2 nearest
   neighbours + union-find completion), then explicitly marks it
   superseded by #261 (descent-parent backbone + 3-nearest links)
   and "kept as the design record, not the rule." Recorded here so
   readers don't quote the stale paragraph as current.
7. **StationAnnex TODO predates the warlord pass.** It still carries
   a "TODO (Phase 1 warlord)… when the warlord pass lands (Phase
   2+)" note — the Warlord mode is fully built, and the annex
   exposes the placement parameter the TODO anticipated. The TODO
   reads as stale.

## 8. Records notes (not code)

- The commission originally named snapshot `24374228`; the branch
  tip advanced to `6c031134` (P3 Publish landing) while the
  commission was being routed, and the gate corrected the brief.
  This set documents `6c031134`.
- The game repo's main local clone was found checked out at an older
  commit (`3c03846`) with `.godot` churn in its working tree when
  this documentation was written. It was left untouched
  (documentation is read-only against the game repo); the snapshot
  documented here was taken from the true remote tip.
- P4 (manifest/harvest) and the publisher claim-tag delta are built
  but unlanded at the time of writing; statements about them in
  [08](08-level-designer-and-workshop.md) are labeled as design, not
  code.
