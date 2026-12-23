# 8. The level designer and the Workshop scatter (issue #313)

Players can author dungeon floors in a built-in editor, publish them
to the Steam Workshop, and — by design — have them **scatter**
deterministically into other players' Act 2 worlds: the same
buildings in everyone's world receive the same authored floors, with
no server and no shared registry.

Status at the snapshot commit: **P1 (format + validator + loader),
P2 (editor), and P3 (publish) are landed in code.** P4 (manifest +
harvest) and the claim-tag delta are built but **not yet landed**;
P5 (scatter runtime) and P6 (tombstone/pool-ops hardening) exist as
specification only. This chapter documents all of it, labeled by
state.

## The governing ruling

**The author paints where things can happen; the Director owns
everything else.** Authors control layout, theme family, spawn, exit,
keys, props, and two *spawn areas* — cells painted as mob spawn area
and boss spawn area. Mob cap, mob type, mob tier, and loot
distribution are **never author inputs**; format v2 refuses v1's
authored mobs/loot/boss by name, and refuses tuning keys (`tuning`,
`difficulty`, `loot_multiplier`, `seed`, `danger`, `economy`, …)
outright.

## The format (landed)

`scripts/dungeon/designed_level.gd` (~925 lines, `class_name
DesignedLevel`):

- Format **v2**; v1 files refuse as unsupported. Canonical JSON
  (recursive key sort; integral floats canonicalized as ints so
  re-parsed files hash identically) with **SHA-256 over the canonical
  bytes as the content identity**; a 64 KB byte cap; the validator
  can pin an expected hash.
- Closed theme palette (6 building-theme families); floor roles
  `ground | middle | top`; grid 24–64; cell size 2.0; cell alphabet
  `. # P R C m b` (floor, solid, and the zone/prop markers).
- **The shared validator** returns the first failing rule's named
  refusal and is null-safe on untrusted input; a second entry point
  additionally returns each rule-group's verdict plus an
  unreachable-floor summary for the editor readout. Rules include: a
  solid border ring; row 1 reserved as the annex doorway row;
  transfer-footprint reservations computed from the same offsets the
  runtime places at; exactly 12 spawn capacity points (a zone
  auto-distributes 4×3, or exactly 12 authored points inside the
  zone); a spawn-safety radius of 8 m between spawn-area cells and
  capacity points; exactly 2 keys per floor; exit exactly-one on
  ground designs only; a boss area on top designs only (required
  there); a prop whitelist (24 types) and prop cap 200; single-claim
  occupancy across spawns/transfers/exit/keys/props; and a flood-fill
  reachability pass — every required target *and every floor cell*
  must be reachable (there is no decorative-enclosure exemption).
- **Director budget parameters** (converted from the spec's proposed
  caps by the P2 amendment; still labeled PROPOSED in code, enforced
  by the Director, gating nothing the author writes): **40 mobs, 625
  credits, 8 elites, 2 champions** per floor. The v1 loot caps were
  retired rather than converted — flagged for the owner to overrule.
- **Loader:** `build_layout()` produces an ordinary `LevelLayout`
  whose `mob_spawns`/`boss_spawns` are exactly the painted areas, so
  the dungeon's whole wave machinery places inside them with **no
  runtime change**. Local files load from `user://designed_levels`.
- **Pending seam:** a static stash (the Warlord playtest pattern);
  the future scatter runtime is expected to write the same seam.

## Runtime consumption (landed)

In the dungeon's building-floor branch, a pending design is
**re-validated at consumption** and consumed only when its role
matches the floor's position (ground = floor 0, top = last floor of a
multi-floor building, middle = strictly between) **and** the
synthesized floor theme is `"floor"` — the scatter excludes the home
building, whose floors stay the Act 1 themes. A refused design falls
back to the generated floor with a loud warning. The pending design
is always cleared.

On a designed floor: the Director composes under the budget envelope
(wave credits capped at the remaining envelope; draft/upgrade phases
stop at the remaining mob/elite/champion allowances), enforced
cumulatively across the floor's waves. Generated floors never set
the envelope and compose exactly as before. The boss is theme-chosen
as on generated floors, but its entrance is constrained to the
authored boss area when one exists. On the final wave's clear, the
floor spawns its **2 authored keys at their authored cells** — never
scattered — feeding the ordinary key contract. A designed ground
floor's exit stands on its authored cell; cab/stairs keep their fixed
offsets. Interior solid cells build as solid boxes, with the annex
doorway band carved out.

## The editor (landed)

`scripts/ui/level_editor.gd` (~1,100 lines) plus a canvas control;
the scene file is a 12-line shell — the entire UI is built in code.
It opens from the main menu beside the Warlord editor; local only.

- Warlord-editor shape: the working data is a plain Dictionary; every
  tool mutates then revalidates.
- A categorized palette (walls / zones / props / spawns / special) —
  **no mob palette, no loot palette**, by the ruling.
- Reserved cells (border, annex row, transfer footprints, spawn
  capacity cells) are unpaintable and rendered as a locked overlay.
- Live validation shows *all* failures, with an unreachable-cell
  highlight on the canvas; budget meters show props vs cap plus the
  Director budget read-only. Grid sizes 24/32/40/48/64.
- Local save/load/delete under `user://designed_levels`: canonical
  bytes on save; save refuses invalid with the validator's named
  rule; no silent overwrite (a confirm dialog); load deliberately
  accepts parseable-but-invalid files for fix-up, unlike the
  runtime's validated loader.
- **Test-play:** the same validation gate; the working level is
  stashed byte-for-byte, the pending seam is set, a deterministic
  playable building's context is stamped (the first playable city
  building with enough floors for the role, found via the world/floor
  derivation), and the game scene-changes to the dungeon. Returning
  restores the stash unchanged and writes no run save.
- Canvas: a single Control with drawn rendering, wheel zoom-at-cursor
  and drag pan (the Deep Tree canvas pattern); left-drag paints;
  spawn-zone drag previews a rectangle and commits on release.

## Publish (landed, P3)

`scripts/ui/level_publisher.gd` (~510 lines, `class_name
LevelPublisher`), wired into the editor's Publish panel behind the
**same validation gate** as save and test-play — publish refuses with
the validator's named rule first.

- Steam access goes through an injectable "UGC surface" seam; the
  production adapter wraps the GodotSteam singleton, guarded by
  SteamManager (app ID 3441590). The test suite injects a fake
  surface, so the flow's state machine is tested without a Steam
  client.
- **Create-vs-update:** the Workshop `file_id` is stored per local
  level in a JSON registry at `user://designed_levels/published.json`
  — deliberately *outside* the level file, whose canonical bytes are
  the content identity. Re-publish updates the stored item in place,
  never a duplicate. The id is recorded the moment creation succeeds,
  before the update submits.
- **Staging:** the canonical level bytes as `level.json` plus a
  **real** 512×512 top-down grid render as `preview.png` (the editor
  canvas's palette: floor/solid/obstacle/mob-zone/boss-area fills,
  spawn-zone outline, exit/key markers, prop dots; deterministic in
  the data), staged under `user://workshop_staging/levels/<name>/`.
- **Item setup:** title from the level; a generated description
  (title, author, theme/role/grid, the Director-composition note,
  format version); visibility Public; exactly one tag:
  **`hintergald-level`**. (Theme tags join only if the owner rules
  them in — Amendment 3 below rules them in as *claim* tags; the
  publisher change is a pending follow-up.)
- **TOS handling:** create-time and update-time agreement states both
  route to an `agreement` state with a message, an Open-Agreement
  action, and a Retry that resubmits the update against the stored
  id. Failures surface the Steam result code **and** name, never a
  bare boolean. States: `idle, creating, submitting, agreement,
  failed, published`. The published message states plainly that
  publishing does **not** add the level to the scatter pool — the
  harvest does.

**Pre-existing Workshop infrastructure (not #313):** the
`WorkshopEcho` autoload — issue #9's daily-echo UGC sharing — is the
precedent the publisher's design reacts against, and the only UGC
query/download code in the tree. Two of its behaviors are flagged in
[10-findings.md](10-findings.md).

## The scatter design (specification; P4 built-unlanded, P5–P6 future)

The remaining design, from the level-designer/Workshop spec as
amended:

- **Eligibility + the roll:** a hash roll (~0.25) decides which
  buildings are scatter-eligible.
- **Assignment — rendezvous over the pinned pool:** highest-random-
  weight (HRW) assignment of pool levels to eligible buildings, with
  append-only stability (adding a level to the pool does not
  reshuffle existing assignments the way `hash % pool` would).
- **The assignment ledger:** persisted at first designation — the
  content hash is pinned at designation, so a played level can never
  change under a save.
- **Manifest + harvest (P4):** a curated manifest of pool levels is
  the sole trust anchor. The harvest pipeline downloads candidate
  Workshop items, hashes the actual bytes, and admits only verified
  levels. Author credit comes from the manifest, not the file.
- **Scatter runtime (P5):** manifest-only upfront; a pending-entry
  state machine (a party barrier floor entry never had before); a
  download screen; fallback + offline semantics (hash mismatch →
  tombstone-for-this-lock fallback to the generated floor); entry
  credit from the manifest.
- **Tombstones + pool ops (P6):** removal of bad levels from the pool
  without disturbing played history.

### Amendment 3 — the manifest merge rule (owner's ruling, 2026-12-23)

The problem: a client on manifest v3 and a client on v4 compute
different rendezvous winners for a building neither has designated
yet — the hash math is deterministic per pool, but the pool is an
input that changes between versions. The strict fix (a shared
first-write-wins registry) is set aside: it would give the project
its first live backend. The owner's design instead:

1. **Selections are recomputable, never reported:** a newer manifest
   *is* the newer pool's selections, because the winner for any
   building is a pure function of the manifest. Receiving the June
   manifest = receiving June's selections for everything not yet
   entered.
2. **Merge rule on manifest update, applied deterministically by
   every client:** buildings already ENTERED keep their ledger entry
   forever (played history is immutable); every building not yet
   entered adopts the newest manifest's math. Designations are
   invisible until entry (undiscovered buildings), so a pre-entry
   winner change is unobservable — convergence is global everywhere
   it can be observed, with no shared state and no server.
3. **What it deliberately does NOT claim:** two saves that *entered*
   the same building under different manifest versions keep their own
   played levels (cross-save played history is not unified — accepted
   as an unobservable-in-play edge; multiplayer is unaffected, the
   host ledger already governs a session).
4. The existing machinery is untouched: the ~0.25 hash roll,
   rendezvous assignment with append-only stability, content-hash
   pinning at designation, the persisted Act 2 ledger, and the
   hash-mismatch → tombstone-for-this-lock fallback.

**Workshop tags as verified claims (harvest-side):** published items
may carry tags stating claims — pool epoch, format version, theme
family, the author's stated content hash — so the harvest pipeline
can pre-filter/sort candidates by tag instead of downloading blind.
**Tags are author-controlled and are NEVER trusted:** harvest
downloads the item, hashes the actual bytes, and believes only the
claims that verify; a lying tag gets the item reclassified or
rejected. The manifest remains the sole trust anchor. One open
mechanism: a full 64-char SHA-256 as a Steam tag may exceed tag
constraints — the build must verify each claim's encoding against
Steam's tag limits; a short-form hash claim remains honest, since the
tag is only a pre-filter hint.

Gate handling recorded with the amendment: the merge rule needs **no
P4 code** (P4's client already adopts the newest manifest wholesale;
the ledger half is P5 scope); the harvest-side tag pre-filter/verify
folds into P4 as a delta before it lands; publisher claim tags are a
small follow-up change against the landed P3 code; P5 builds the
merge rule as specified.
