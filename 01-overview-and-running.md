# 1. Overview and running the game

## What the game is

HinterGald is a first-person, co-op-capable dungeon crawler with an RTS
layer and an open-world second act. One run looks like this:

1. **Act 1** — six procedurally generated arena levels in a fixed axis:
   village → dungeon → depths → supermarket → Misty Docks → Warlord's
   Domain. Each arena level is five waves of monsters, then a key hunt.
   A station annex attached to every arena offers a vendor, a heal pad,
   bounties and the elevator to the next level.
2. **The reveal** — clearing Warlord's Domain (an RTS battle) sinks the
   arena walls and reveals that the arena stood inside a procedurally
   generated open world all along.
3. **Act 2** — the open world: settlements of enterable buildings, each
   with multiple synthesized interior floors to clear, connected by a
   derivable railway network with a rideable train. Clearing buildings
   raises the world's danger and is the long-term progression loop.

Alongside the run structure sit: a daily seeded challenge with ghost
"echo" replays, a standalone RTS match mode (Warlord), a LAN mode that
needs no Steam, and a level designer whose output publishes to the Steam
Workshop.

## Technical identity

- **Engine:** Godot 4.7, GL Compatibility renderer, 1280×720 viewport
  (`project.godot:287-290`).
- **Steam app ID:** **3441590**, held in code as
  `SteamManager.STEAM_APP_ID` (`scripts/autoload/steam_manager.gd:11`).
  A `steam_appid.txt` next to the executable (exports) or at the project
  root (editor) **overrides** the constant — test builds use the file to
  swap app IDs (for example the demo build) without rebuilding.
- **Steam is never a hard dependency.** If the Steam singleton is absent
  or init fails, the game warns and runs solo/offline
  (`steam_manager.gd:36-64`).
- **Exports:** `export_presets.cfg` defines Linux and Windows Desktop
  presets.
- **Vendored addon:** `addons/godotsteam/` — the GodotSteam GDExtension
  (binaries for Windows/Linux/macOS/Android plus the editor plugin).
  `steam_input/hintergald_actions.vdf` is the Steam Input action
  manifest.

> The game repository's own `README.md` predates most of the current
> game and contradicts it in several places (engine version, the
> Spacewar test app ID, controls, project layout). See
> [10-findings.md](10-findings.md) §1. This documentation set supersedes
> it.

## How to run it

1. Open the repository as a Godot 4.7 project (standard edition, not
   .NET). The GodotSteam GDExtension is already vendored under
   `addons/godotsteam/` — no separate download is needed.
2. Press Play. The game boots into a loading scene (below), then the
   main menu.
3. **Play Solo** works with no Steam client. Steam multiplayer needs
   Steam running and signed in; LAN multiplayer needs neither.

## The boot flow

The main scene is **not** the menu — it is a boot/loading scene
(`scenes/ui/boot.tscn` → `scripts/ui/boot.gd`, issue #256):

1. Boot derives the Act 1 home anchor (the world location the reveal
   will use) and warms that railway's chunk set into the local
   WorldCache behind a progress bar. Warming is an optimization, never
   a gate: an empty anchor or a 30-second no-progress stall hands off
   anyway (`boot.gd:21, 36, 88`).
2. Handoff to the **main menu** (`scenes/ui/main_menu.tscn`, ~3,700
   lines of UI code): mode tabs (solo / Steam multiplayer / LAN /
   Warlord / daily), class select, save-slot continue UI, lobby UI,
   settings, and links to the Warlord map editor and the level
   designer.
3. In game, **all scene loads are performed by NetworkManager** — the
   dungeon, the Act 2 world, building floors, the station, and Warlord
   matches — so solo and multiplayer share one transition code path
   (see [03-multiplayer-networking.md](03-multiplayer-networking.md)).

## Repository map

| Path | Contents |
|---|---|
| `scripts/` | All GDScript, grouped by domain (below) |
| `scenes/` | `.tscn` scenes mirroring the script domains: dungeon, fishing, items, levels, mobs, player, rts, station, terrain, ui, world |
| `data/` | Designer-editable Godot resources (`.tres`) plus one JSON — see below |
| `assets/` | Sprites, models (KayKit/Kenney packs, "Modular Village"), audio, icons, shaders, UI art |
| `addons/godotsteam/` | The GodotSteam GDExtension |
| `tests/` | `playtest.gd` — the one large automated suite; `lan_loopback` harness; `LAN_QA_CHECKLIST.md` |
| `tools/` | Level-baking tools, multiplayer/baked-continue check harnesses, screenshot harnesses |
| `steam_input/` | Steam Input manifest and notes |
| `translations/` | Localization files |

`scripts/` by subfolder (file counts at the snapshot): autoload 15,
rts 24, terrain 20, world 19, ui 16, combat 9, dungeon 9, station 9,
data 6, fishing 6, items 6, procgen 6, progression 4, systems 4,
audio 2, mobs 2, effects 1, player 1 — 196 scripts in total.

## The `data/` inventory — what drives the game

All designer data is Godot `.tres` resources except one map JSON:

- `data/classes/` — 4 classes: warrior, rogue, mage, architect.
- `data/items/` — 54 items (exactly what `ItemDB` loads at boot).
- `data/mobs/` — 21 mob definitions.
- `data/levels/` — 8 level themes: village, dungeon, depths,
  supermarket, apex, mason_vault, misty_docks, warlord.
- `data/specials/` — 6 relic specials.
- `data/maps/standard.json` — the Warlord "Standard" map (resource-node
  layout; `format_version: 1`).

Gameplay tuning for the RTS layer lives separately in
`scripts/rts/rts_tuning.cfg` (see
[06-warlord-rts.md](06-warlord-rts.md)).
