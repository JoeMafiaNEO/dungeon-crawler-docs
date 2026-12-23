# HinterGald — Project Documentation

**HinterGald** (repository: `JoeMafiaNEO/dungeon-crawler`) is a lightweight
multiplayer dungeon hack-and-slash built with **Godot 4.7** and the
**GodotSteam** extension. It renders 2D billboard sprites in 3D space, uses
Steam peer-to-peer lobbies with **no dedicated servers**, and layers several
games inside one run:

- **Act 1** — a sequence of procedurally generated arena levels (village,
  dungeon, depths, supermarket, docks) ending in an RTS battle,
  *Warlord's Domain*.
- **Act 2** — an open, procedurally generated world of enterable multi-floor
  buildings, revealed after Act 1, connected by a working train network.
- **Warlord** — a full real-time strategy layer (also playable as a
  standalone match mode) with four civilizations, an AI opponent, seasons
  and events.
- **Player-authored levels** — a built-in level designer whose levels
  publish to the Steam Workshop and (by design) scatter deterministically
  into other players' worlds.

This documentation set describes the project as it exists in code on the
**`update-1.1`** branch at commit **`6c031134`** (2026-12-23), cross-checked
against the project's design records. Where the code and the recorded
design disagree, the disagreement is documented in
[10-findings.md](10-findings.md) rather than silently harmonized.

## Contents

| File | What it covers |
|---|---|
| [01-overview-and-running.md](01-overview-and-running.md) | What the game is, how to run it, the boot flow, and the repository map |
| [02-architecture-and-saves.md](02-architecture-and-saves.md) | The autoload layer, the static-state model, and the complete save system (profile, run slots, portable character builds, Steam Cloud) |
| [03-multiplayer-networking.md](03-multiplayer-networking.md) | Steam P2P and LAN transports, the peer-ID rules, lobbies, session lifecycle, RPC discipline, voice chat |
| [04-world-and-generation.md](04-world-and-generation.md) | Procedural generation: Act 1 arenas, themes, waves and the AI Director; the Act 2 world generator, streaming and the WorldCache; buildings and floors |
| [05-gameplay-systems.md](05-gameplay-systems.md) | Classes, items (handmade and procedural), abilities, combat math, mobs, XP, ASCEND, the Deep Tree, death and revival |
| [06-warlord-rts.md](06-warlord-rts.md) | The RTS layer: control modes, economy, buildings, the 32-unit roster, four civilizations, the AI Warlord, matches, seasons, farming |
| [07-act2-and-the-train.md](07-act2-and-the-train.md) | The reveal, world entry, building clearing and leaderboards, the train network, and Act 2 location saves |
| [08-level-designer-and-workshop.md](08-level-designer-and-workshop.md) | The designed-level format, validator and editor; Workshop publishing; the manifest/harvest/scatter design and the manifest merge rule |
| [09-development-workflow.md](09-development-workflow.md) | How the project is built and verified: the 8-step flow, the test suite and census discipline, branch and lockdown rules |
| [10-findings.md](10-findings.md) | Code-vs-design disagreements and stale records found while writing this documentation |

## Conventions used in these documents

- Code references are given as `path:line` relative to the game repository
  root, at the snapshot commit above. Line numbers drift as the branch
  moves; the file and function names are the durable anchors.
- "The server" always means the **host player's machine**. There is no
  dedicated server anywhere in this project.
- Numbers quoted from tuning files are the shipped values at the snapshot
  commit. Several systems self-label their magnitudes as placeholders
  pending the project owner's tuning pass; the formulas and structures
  are the design.
