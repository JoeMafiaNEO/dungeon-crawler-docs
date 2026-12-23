# 3. Multiplayer and networking

## Shape in one paragraph

There are **no dedicated servers**. One player's machine is host and
game server; everyone else is a client of that host. A single
autoload, **NetworkManager** (`scripts/autoload/network_manager.gd`,
~2,500 lines), owns the whole session: lobby, transport, host
settings, scene-transition broadcasts, the Act 2 train, the ASCEND
vote, and continued-run re-hosting. All synchronization is
**hand-rolled RPC** — the project contains zero
`MultiplayerSynchronizer` nodes; there is no automatic property
replication anywhere.

## The two transports

An enum in NetworkManager selects between:

**Steam P2P (default).** Built on the GodotSteam GDExtension, which
supplies both the `Steam` singleton (lobby/overlay/friends API) and
`SteamMultiplayerPeer` (a Godot `MultiplayerPeer` backed by Steam
P2P). Game code only ever calls these; nothing else touches the addon
directly except `SteamManager` (init) and `VoiceManager`'s backend.

**LAN / ENet (issue #70).** Plain `ENetMultiplayerPeer` on port
**7777**. No Steam lobby, **no saves** (LAN runs are never persisted),
cosmetic unverified player names; the host supplies a site-local IP
for the join screen. Leaving a session resets the transport back to
Steam.

**Solo** is not a third transport: `play_solo()` installs an
`OfflineMultiplayerPeer`, sets `is_host = true`, and loads the dungeon
directly — so server-side code paths work identically in single
player.

## The peer-ID rules (the most load-bearing doctrine in the file)

Two ID namespaces exist and must never be mixed. The file documents
this at unusual length (`network_manager.gd:373-386`) because it
already caused a shipped bug:

- **`server_peer_id` = 1** — the server's **Godot multiplayer peer
  ID**. Always 1: `SteamMultiplayerPeer.create_host()` sets the
  host's `unique_id` to 1, and ENet servers are peer 1 too. **This**
  is what `rpc_id()` targets and `get_remote_sender_id()` comparisons
  must use.
- **`server_id`** — on Steam, the host's **64-bit Steam ID**. Used
  only for Steam API calls and lobby UI. Comparing or RPC-ing with it
  on Steam silently breaks: the recorded incident is the RTS
  wave-start key never firing because a sender check compared peer id
  `1` against the 64-bit Steam ID.

Peer IDs are per-session and change every session; Steam64s are
stable identity. Anything persistent (saved rosters) is therefore
keyed by Steam64, and the dungeon's register handshake records the
session's peer→Steam64 mapping. The host's own local calls produce
sender `0`, which all guards treat as "the server itself."

> One caveat lives in [10-findings.md](10-findings.md): on LAN,
> `server_id` is in practice loaded with a peer ID, which works only
> because the namespaces coincide numerically there.

## Lobby flow (Steam)

**Host** (`host_lobby(slot)`): resets the session stores, creates a
`SteamMultiplayerPeer` host, then `Steam.createLobby(type, cap)` with
the type from the chosen visibility (public / friends-only / private)
and the player cap (default **4** of a hard `MAX_PLAYERS` of 12). When
Steam answers, the host publishes **lobby data** — string key/value
metadata any Steam user can read: a `game="dungeon-crawler"` tag, the
lobby name, difficulty, loot multiplier, difficulty preset, player
cap, visibility, a `fresh_builds_only` flag, advanced-mode
multipliers when applicable, a custom rarity distribution as JSON —
and for Warlord lobbies, the mode/map name/map hash/faction
configuration. The lobby is then set joinable and the roster
refreshes.

**Browse:** a Steam lobby-list request filtered by the `game` tag at
worldwide distance; results surface as `{id, name, players,
max_players}`. (The browser's capacity figure has a known defect —
see findings.)

**Join** (`join_lobby(id)`): arms a **15-second join timeout** (the
failure message is "Couldn't reach the host (timed out)"), then
`Steam.joinLobby(id)`. If the joiner *is* the lobby owner, it is a
host echo — the existing host peer is kept and only the roster
refreshes. Otherwise the client uses
`SteamMultiplayerPeer.connect_to_lobby(lobby_id)` — explicitly **not**
`create_client(owner)`, which hangs forever on "Joining…". Host
settings are then **pulled from lobby data**. On connect, the timeout
disarms and session-loss detection arms.

**Roster and names.** `lobby_members` is an array of **Steam64s on
Steam** (rebuilt from Steam on every membership change) and of
**peer IDs on LAN**. `member_name(peer_id)` translates a peer ID
through the session's peer→Steam64 map on Steam, or reads the
cosmetic LAN name table on LAN, falling back to `"Player %d"`.

**Lobby-phase extras.** Ready states: clients send their ready flag
to the server; the host stores and re-broadcasts; the Start button
requires *every* member ready. Invites go through the Steam overlay
dialog. **Kick:** LAN hosts can disconnect a peer; on Steam, kick is
an admitted no-op (see findings).

## Session lifecycle

- **Fresh game:** `start_game()` (host-only) picks the village seed,
  computes the baked-content hash, makes the lobby unjoinable, and
  broadcasts `load_dungeon`. LAN skips the lobby step.
- **Scene transitions are host broadcasts, not per-client
  decisions:** `load_dungeon`, `load_station` (elevator cab),
  `load_world` (Act 2 street), `load_floor` / `load_world_from_floor`
  (party-together building entry/exit) — all
  `@rpc("any_peer", "call_local")` on NetworkManager, so the host
  executes the same function locally and one code path serves
  everyone. Each peer captures its *own* player state before a hop.
- **Daily:** `play_daily()` — same shape as solo, seed from
  `DailyRun.get_today_seed()` (the deterministic `YYYYMMDD` integer;
  one attempt per day; the leaderboard is Steam-backed via the
  Leaderboard autoload).
- **Continue (solo):** validates the save version, refuses pre-roster
  legacy MP saves with a named message (no converter, by ruling),
  routes legacy Act 1 saves, restores statics, and loads the
  dungeon/cab/world scene per the save's context.
- **Continue (multiplayer):** re-hosts a **new** Steam lobby,
  restoring difficulty/loot and the save's stored visibility (legacy
  saves default to friends-only). The lobby data is marked
  `continued_run=1` with a `run_id`; guests rejoin through the
  staging UI. On start, the host **restores its own state first,
  then broadcasts** the matching load — restoring after the
  broadcast was a real bug (clients pulled empty statics). Guests
  recover their characters through the register/pull machinery,
  matched to the saved roster **by Steam64**.
- **Leaving:** `leave_lobby()` leaves the Steam lobby, clears every
  session store, closes the peer, installs an offline peer, and
  deliberately latches the session-loss detector first so your own
  teardown cannot present as a host death.
- **Session loss (issue #133):** previously nothing handled a
  vanishing host at all. Now a client that finished connecting is
  watched two ways — the engine's `server_disconnected` signal
  **and** a ~1 Hz poll of the peer's connection status (the signal
  alone could not be trusted after an abrupt Steam host-kill). Both
  funnel into a latched detector that emits `session_lost` exactly
  once; the HUD and menu present it and run the shared teardown.

## RPC discipline

Two complementary rules, applied consistently across
`network_manager.gd`, `dungeon.gd`, `player.gd`, and
`warlord_match.gd`:

1. **Server-bound RPCs** are `@rpc("any_peer", …)` shells whose first
   act is `if not multiplayer.is_server(): return`; they then read
   the real sender from `get_remote_sender_id()` — a claimed identity
   is never a parameter. Where the treatment needs testing, it is
   split into a `_foo_as(sender, …)` core the suite drives directly
   (the "#135 pattern"). A save-state submission additionally ignores
   the claimed Steam ID in its payload and binds the submission to
   the server's own register-time mapping for that sender (issue
   #108).
2. **Client-bound RPCs** (things only the server may legitimately
   send) are `@rpc("any_peer", "call_local")` — `"authority"` mode is
   avoided because node authority defaults to peer 1 and breaks
   under Steam peers — and each body starts with the **#277 guard**:

   ```gdscript
   var sender := multiplayer.get_remote_sender_id()
   if sender != 0 and sender != server_peer_id:
       return
   ```

   (sender `0` = the server's own `call_local` execution;
   `server_peer_id` = the server's broadcast.) The canonical
   statement of the pattern is the Warlord break-vote guard: without
   it, any client could invoke a server-broadcast function directly
   and freeze/unfreeze the match. A variant guards *owner*-originated
   syncs against the node's own authority instead.

Reliability: RPCs default to reliable unless marked `"unreliable"` —
used only where loss is harmless (voice packets, the revive-pool
sync).

## State sync patterns

- **Deterministic generation instead of replication:** every peer
  generates the same level locally from the broadcast (theme, seed,
  level number) — generation inputs travel, geometry doesn't.
- **Pull, don't push (the #135 pattern):** a (re)joining client
  asks; the server answers *that peer only*. In the dungeon, on
  `_ready` (retried until spawn) the client sends `register_class`
  (class id + its Steam64) and `request_state` to the server peer.
  The server replays, to the requester alone: every registered
  player, every living mob (with full variant/champion record),
  every unclaimed pickup/key, RTS factions/units/buildings, and
  bounties. Because a one-shot spawn broadcast can be missed
  mid-scene-change, the server also **re-offers the whole roster
  periodically**; spawn is idempotent.
- **Register = identity + roster gate:** the server records
  peer→Steam64, matches the joiner against a continued run's saved
  roster **by Steam64**, rejects strangers from roster-locked
  lobbies, and restores the saved class/state — with one exception:
  an off-class lobby pick stands only if a **saved-class notice**
  was provably delivered to that member in the lobby. "No notice, no
  reset" is the stated race-proofing rule.
- **Act 2 world pull:** a client whose world loads without a home
  anchor requests the server's snapshot (reveal state, the Act 2
  record, train state + elapsed, world time) in the run record's own
  shape, retried until applied, and restores through the same
  functions a continue uses.
- **Train (issue #244):** state lives in `Dungeon.train_state`,
  server-owned; its RPCs ride NetworkManager because it is the only
  host present in every scene. Motion is **parametric**: the server
  broadcasts state + its elapsed milliseconds; each peer stamps a
  local departure tick and computes position locally from the
  deterministic route functions — **no per-frame position RPCs**.
  See [07-act2-and-the-train.md](07-act2-and-the-train.md) §5.
- **Host-authoritative one-way mirrors:** host settings reach clients
  via lobby data (Steam) or a single config RPC (LAN). The Mason's
  Vault gate is host-computed from per-peer *cipher-complete
  booleans* — each peer reports one boolean computed from its own
  profile; fragments, counts, and identity never cross the wire.
- **Disconnect cleanup is centralized** in
  `_on_peer_disconnected`: LAN name erased and roster re-broadcast,
  vault record/seat removed (a party blocked only by the departed
  peer can now open), the server force-ends the peer's fishing
  session and farm-plot leases, and an open ASCEND vote drops the
  departed vote and re-evaluates (the initiator leaving clears the
  vote entirely). Death similarly re-evaluates the vote.

## Content/version handshakes — refuse loudly, never desync silently

- **Baked levels (issue #138):** level loads carry a baked-content
  hash; a peer whose shipped baked scene hash differs (or who ships
  none) emits `baked_version_mismatch` and **does not change scene**.
- **Warlord maps (issue #266):** the host's picked map travels as
  canonical JSON + hash — advertised in lobby data and pushed to each
  joiner on connect. Every receiver runs parse → format-version →
  **hash** → full validation; any failure rejects the map without
  acking or loading. The host's launch guard refuses to start until
  **every** joined peer has acked, and the launch broadcast
  re-validates on every peer.
- **The ASCEND vote (issue #312)** is the cleanest statement of the
  house style: server-owned vote state, a pure static resolver so the
  test suite drives the truth table without a scene tree, voters =
  the *living* players only, and on unanimity every peer executes
  the ascend **on its own profile** via a guarded client RPC.

## Voice chat (issue #196)

`VoiceManager` (`scripts/autoload/voice_manager.gd`) is the only
place game code touches voice, behind a replaceable capture backend
over the Steam Voice API, read defensively so API shape variance
degrades to silence, never errors. Transport rides the existing RPC
mesh: compressed blobs get a 16-bit sequence header and go out as one
unreliable `any_peer` RPC; the server has **no authority** over voice
and nothing voice-shaped enters a snapshot or save. Receiving is
per-sender rigs (flat in the lobby, spatialized in-world), with a
100 ms jitter buffer, silence-insertion on sequence gaps,
duplicate/stale drop, a 40 packets/sec/sender flood cap, and purely
local per-peer mute/volume (persisted in the profile, never
networked). Transmit is **off by default**; "auto" mode is
push-to-talk on keyboard/mouse and voice-activation on gamepad.

PvP audibility ships at a provisional mode — party full band,
enemies audible only inside 8 m and ducked to 0.5 — as a single pure
function, explicitly pending the project owner's ruling. Solo and
session-less play: fully inert.

## Warlord standalone mode (brief)

`host_mode = "warlord"` reuses both transports but is **not** a
dungeon run: matches write no run save. A 12-slot table (human / ai /
closed × difficulty tier × team) is the source of truth; it
serializes to a compact token string for lobby data and the launch
RPC, and the Steam member cap is derived from the Human-slot count,
clamped 2..12. The mode itself is documented in
[06-warlord-rts.md](06-warlord-rts.md).
