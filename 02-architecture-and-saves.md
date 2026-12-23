# 2. Architecture and the save system

## The autoload layer

Fourteen autoloads are registered in `project.godot:296-311`, in load
order. They are the game's permanent infrastructure; everything else is
scene-scoped.

| # | Name | Responsibility in one line |
|---|---|---|
| 1 | **CrashLog** | Crash breadcrumbs: an append-only, immediately-flushed log at `user://breadcrumbs.log` (rotates at 512 KB), operation brackets, memory telemetry, a clean-exit marker, and a player-consented crash report on the next launch if the last exit was unclean. |
| 2 | **SteamManager** | GodotSteam initialization and the per-frame callback pump; caches the local Steam64 ID and persona name; emits `steam_ready`. The game runs without it (solo/offline). |
| 3 | **NetworkManager** | The session layer: Steam P2P and LAN transports, lobbies, host settings, scene-transition broadcasts, the Act 2 train, the ASCEND vote, continued-run re-hosting. Detailed in [03-multiplayer-networking.md](03-multiplayer-networking.md). |
| 4 | **ItemDB** | Loads every `ItemData` resource under `res://data/items` into an id→item map at startup (54 items at the snapshot). |
| 5 | **AudioManager** | Central audio: dual-player music crossfade, pooled 2D/3D SFX. All sounds are **synthesized in code** (`scripts/audio/`); dropping an `.ogg` at `assets/audio/sfx/<name>.ogg` or `assets/audio/music/<theme>.ogg` overrides the synth. Music generation runs on a thread. |
| 6 | **SaveManager** | The entire persistence layer — the rest of this chapter. |
| 7 | **DailyRun** | The seeded daily challenge: seed = the `YYYYMMDD` date integer, one attempt per day, score = cycle×1000 + level×10 + kills. State lives in settings, not the profile. |
| 8 | **Leaderboard** | Steam leaderboards: `daily_depth`, `daily_speed`, one clear-time board per building, and aggregates (`fastest_building_clear`, `fastest_boss_kill`, `most_buildings_cleared`). All calls no-op without Steam. |
| 9 | **EchoRecorder** | Records daily-run "echoes" (ghost replays) at 10 Hz into a compact custom binary format under `user://echoes/`. Pure observation: zero RNG, zero gameplay interference. |
| 10 | **WorkshopEcho** | Steam Workshop sharing for echoes: uploads the day's best echo, queries the day's tag, downloads the top 3 for ghost racing. Silent no-op offline. (Not part of the level-designer Workshop system — see [08](08-level-designer-and-workshop.md) and the caveats in [10-findings.md](10-findings.md).) |
| 11 | **CRTManager** | A full-screen CRT shader overlay (scanline drift/flicker) on a CanvasLayer below the UI. Toggle persisted in the profile; default **on**. |
| 12 | **SteamInputAdapter** | The only place game code touches Steam Input. When a valid Steam session resolves the **full** gameplay action set, Steam actions are translated into the existing InputMap verbs on a reserved sentinel device and native joypad bindings are swapped out; any missing handle leaves native pad input solely in control (**fail-closed**). Also owns the menu action set and glyph/origin lookups. |
| 13 | **InputSource** | Tracks which device family produced the most recent input (keyboard/mouse vs pad) so menus and prompts render the right glyphs. Observes only — never consumes events, never gates gameplay. |
| 14 | **VoiceManager** | Spatial voice chat over the existing RPC mesh. Transmit defaults **off**. Detailed in [03](03-multiplayer-networking.md) §8. |

One file sits in `scripts/autoload/` but is **not** an autoload:
`test_driver_mn.gd`, a flag-gated in-game test driver. See
[10-findings.md](10-findings.md).

## The static-state model

Scenes are disposable; runs are not. Because levels, the world, and
building floors are separate scene instances, run state that must
survive `change_scene_to_file` lives in **static variables on the
`Dungeon` class** (`scripts/dungeon/dungeon.gd`), set before each scene
change and read by the next scene's `_ready`. The main groups:

- **Next-level handoff:** `next_theme_id` / `next_seed` /
  `next_level_number`, `next_wave`, `next_player_count`,
  `saved_player_state(s)`.
- **Act 1 axis:** `act1_step` (−1 = axis closed/legacy rules, 0–5 =
  levels completed while open) and `vault_return_theme`.
- **Reveal state:** `revealed`, `buildings_cleared`, `home_anchor`.
- **Act 2 record mirror:** `act2_context` (`""` = Act 1, `"world"`),
  cleared-building list, train cities + set version, `train_state`,
  anchor building/doorstep, last transition, per-player positions,
  `world_time`.
- **Building-floor ledger:** `floor_key` / `floor_index`,
  `floor_masks` (building → cleared-floor bitmask; sparse — only
  entered buildings appear), `floor_counted` (exactly-once counting).

`Dungeon.act2_record()` serializes the Act 2 group into the run save;
`restore_act2_state()` validates and restores it entry by entry. See
[07-act2-and-the-train.md](07-act2-and-the-train.md) §6.

## The save system (`scripts/autoload/save_manager.gd`)

### Two layers

1. **Account profile** — meta that follows the player across
   everything: `user://profile_<account>.cfg`, where `<account>` is
   the Steam ID, or `"local"` when headless/offline. A ConfigFile with
   a `"meta"` section plus `"collections"`, `"characters"`, and
   settings sections.
2. **Run slots** — one run per file: `user://runs/<mode>_<slot>.cfg`.
   Slot paths derive from (mode, slot) **only** — never from class —
   so switching class cannot clobber a slot.

The two save modes are `solo` and `mp`. **LAN and Warlord sessions have
no slot files at all**: the slot API rejects any other mode. LAN runs
are never saved; Warlord matches are match-scoped.

**Slots are effectively unlimited.** Despite a legacy `MAX_SLOTS := 3`
constant (defined, never referenced — see findings), a 2026-10-11
ruling made slots dynamic: the runs directory is scanned for
`<mode>_<int>.cfg` files, and the only enforced bound is
`MAX_DYNAMIC_SLOTS := 999`.

### Run file format (frozen contract)

Each slot file is a ConfigFile holding **one Dictionary** under section
`"run"`, key `"data"`; version and timestamps are stamped *inside*
that dict by `save_run()` — the only sanctioned writer. `SAVE_VERSION`
is **2**. Top-level fields include: `theme_id`, `level_number`, `seed`,
`wave`, `at_station`, `is_multiplayer`, host difficulty/loot (MP), the
lobby record (MP), the **roster** (MP), `class_id`, `player_state`,
`saved_at`, `save_version`, and `save_seq` (cloud ordering).

- **Roster entries (MP)** are keyed by Steam64 ID: `{steam_id,
  player_name, class_id, player_state, rts_faction, is_host}`. In MP
  runs the top-level `class_id`/`player_state` are a derived mirror of
  roster[0] (the host) for backwards compatibility; roster[0] is
  authoritative. In solo runs those keys are the primary record.
- **Migration:** every loaded run passes through `migrate_run()` —
  pure, idempotent, never deletes keys; unknown keys at any level must
  survive round-trips. The only transform today is v1→v2 (a stat-rate
  change applied to the top-level state and every roster entry
  together).
- **Legacy MP saves** (pre-roster) load but restore nobody; they are
  detected and refused with a named player-facing message. By the
  project owner's ruling there is deliberately **no converter**.
- **Writes are atomic:** the ConfigFile is saved to `<path>.tmp` and
  renamed over the target. Death clears only that slot, and writes a
  zero-length cloud tombstone so the run cannot resurrect from the
  cloud.
- **Legacy import:** pre-slot saves (`user://solo_<class>.cfg`,
  `user://run_save.cfg`, `user://savegame.cfg`) are imported
  copy-only — originals are never deleted — newest-first into free
  slots / merged into the profile.

### Character records — the portable build (issue #290)

The character *build* is **profile-level and mode-independent**, keyed
by class, in the profile's `"characters"` section. A build earned in
solo can be taken into multiplayer; world progress never ports.

The build subset (`CharacterRecord.BUILD_KEYS`) is: level, XP, stat
points and spends, specialization, affinity, family collection, run
signatures, Deep Tree seed/owned/lifetime, inventory, and the equipped
special. On `save_run`, the local player's build is written back to
the one character record and the run dict stores only a
`character_ref` marker — there is never a second copy of the build. On
`load_run` the record is merged back in before any consumer reads the
run; a missing record degrades to a fresh build, never a crash. A
*fresh* build never overwrites an earned record.

Join validation is by **regeneration**: Deep Tree purchases recompute
from (seed, coordinates, lifetime counters), and procedural-item
affixes re-roll from stored seeds against legal pools. A build the
server cannot regenerate does not enter.

### Steam Cloud

- **Write-through** on every profile/slot save; **read-through** at
  boot. Cloud keys are the `user://`-relative paths. Every call is
  guarded — headless/offline is local-only with zero errors.
- **Ordering (issue #243):** copies are ordered by a content-embedded
  monotonic `save_seq`, never by the `saved_at` clock string alone.
  The boot verdict comes from a pure decision function: higher seq
  wins; the legacy timestamp comparison survives only as a strict-win
  fallback.
- **Non-destructive:** a winning cloud fetch over an existing local
  file first preserves the local bytes at `<path>.precloud` (never
  uploaded, invisible to slot listing). A zero-length cloud file is a
  clear **tombstone** — never restored. Boot also enumerates the
  cloud's own file list so runs that exist only in the cloud (a fresh
  device) are restored.
- **Failure surfacing:** failed mirror writes never fail the local
  save; they increment counters, warn once entering and once leaving
  the degraded state, and are exposed via `cloud_status()`.

### Profile meta

Seeded defaults cover: unlocked items and achievements, Architect
cipher fragments (the Mason's Vault poem, indices 0–7), the combo
codex, `architect_unlocked`, `mason_vault_cleared`, vault specials
(earned Relic Vault special ids), apex and dock trophies, lifetime
counters (runs, kills, deepest cycle, cash earned), and
`ascension_count`.

- **Achievements** are a hardcoded table in code (4 entries at the
  snapshot; unlocking can grant items). This is distinct from the
  held Steam Achievements feature.
- **Ascension (#312):** `ascension_count` is a permanent profile
  counter; the XP multiplier is `1.0 + 0.05 × min(count, 10)` (cap
  +50%). Ascending validates → increments → clears **only the run
  slot**. Per the owner's 2026-12-13 clarification, the wipe never
  touches the character record, Deep Tree, family collection, or
  vault specials. Warlord matches refuse ASCEND outright. See
  [05-gameplay-systems.md](05-gameplay-systems.md) §7.
- **Collections:** affinity family collections are per-class account
  meta in the profile's `"collections"` section, union-merged on
  spawn so no write can downgrade another.

### Two settings stores — do not confuse them

- `user://settings.cfg` — a separate ConfigFile (holds DailyRun's
  `"daily"` state).
- **Profile-embedded settings** — arbitrary sections on the profile
  file: volumes, the CRT toggle, voice settings. `user://audio.cfg`
  is a legacy volume store, kept only as a migration source/fallback.

### Test seams

SaveManager exposes `_test_account_pin` (pins profile resolution to a
scratch account), `_test_runs_dir` (redirects all slot paths), and a
`_cloud_backend` injection point (production never reassigns it; the
test suite source-pins that). No test ever touches the real profile
or real saves.

### `user://` layout (complete)

```
profile_<steamid|local>.cfg    account profile
settings.cfg                   DailyRun state
runs/solo_<n>.cfg, mp_<n>.cfg  run slots (+ .tmp staging, .precloud sidecars)
audio.cfg                      LEGACY volume store (migration source only)
breadcrumbs.log / .old.log     CrashLog
echoes/<YYYYMMDD>.dat          EchoRecorder ghost files
workshop_staging/              Workshop staging (echoes; designed levels)
designed_levels/               local designed levels + published.json registry
world_cache/                   WorldCache chunk files (disposable)
logs/godot.log                 engine logs (read by CrashLog's composer)
solo_<class>.cfg, run_save.cfg, savegame.cfg   pre-slot LEGACY files (never deleted)
```
