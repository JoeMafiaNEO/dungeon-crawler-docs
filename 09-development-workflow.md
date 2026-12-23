# 9. Development workflow

How update 1.1 is actually built, verified, and landed. This chapter
describes the studio's working discipline as recorded in the
project's own standing rules.

## The 8-step flow (owner's training, 2026-10-19 — every task)

1. Pull latest code
2. Identify the problem
3. Identify the solution
4. Implement the solution
5. Verify the solution if possible
6. Ensure latest code
7. Review code changes
8. Push the solution to the relevant branch

Studio checkpoints live inside the flow: step 5 is the suite +
script-error census discipline (below); step 6 is the pre-push tip
re-read via the GitHub API (never a local mirror); step 7 includes
the builder's pre-push report and the gate's confirmation read; step
8 happens on the District Manager's push word only, to the working
branch — **never to the locked branches**.

## Branches and lockdowns

- **`main`** — frozen at `3556d99` (2026-10-11). Nobody pushes,
  merges, or touches it until the owner lifts the lockdown.
- **`experimental-tweaks`** — frozen at `32429f5a` (2026-11-24),
  under the same rule. Merges toward either locked branch are the
  owner's call only (a merge toward experimental-tweaks was declined
  2026-12-13; both branches stay locked).
- **`update-1.1`** — the current working branch. All development
  lands here, one issue phase at a time, as single commits whose diff
  is exactly the phase's files.

Pushing to a locked branch is a firing-policy violation.

## The test suite and the census discipline

The suite is `tests/playtest.gd`, run headless with the project:

```
Godot --headless --path . -s tests/playtest.gd
```

(Godot binary: the project pins **Godot 4.7.2**; the suite runner is
`playtest.gd`, not a `run_all` script.)

**A green suite does not prove the touched scripts parse.** The
project has been bitten repeatedly by "green but hollow": a parse
error in one script silently aborts test functions (0 asserts run)
while the suite still reports green. The standing verification
ritual therefore includes:

- **The cache ritual, every run:** delete
  `.godot/global_script_class_cache.cfg`, run
  `Godot --headless --path . --import`, and **confirm the cache file
  exists** before running the suite. A stale or absent class cache
  produces hollow cascades on good code (the committed cache is
  known-stale).
- **A fresh, unique data directory per run** (`XDG_DATA_HOME`
  pointed at a uniquely named directory). The suite is not
  idempotent across back-to-back runs on a shared `user://`, and
  concurrent Godot sessions on one machine interfere through it.
- **The SCRIPT ERROR census, every run:** `grep -c 'SCRIPT ERROR'`
  over the full log, plus eyeballing any hits, plus confirming each
  touched section's "done" line printed. A wrong-signature call
  aborts its test function mid-section; later asserts never execute;
  the Results line still reads 0 failed.
- **A parse/load check of every touched script** (headless boot with
  a generous quit window), in addition to the suite count.
- **Long runs log into the workspace, never `/tmp`** — temp space
  dies with the machine and has eaten run records.
- Scene integration checks that simulate input run under **Xvfb**,
  not `--headless` (the headless display driver ignores mouse mode,
  so input legs fail spuriously).
- Known flake classes (an RTS watchdog pair, an RNG pin, a
  frame-cost pin, a rift-drift pin) are adjudicated by **identical
  re-run**: a fail that clears on the identical re-run is a flake; a
  fail that appears identically twice is a persistent baseline red
  and is reported as such.

At the snapshot commit the suite stands at **18,271 passed / 0
failed** with a SCRIPT ERROR census of 0 (the P3 publish gate,
2026-12-23).

## Photo proof on all pushes (owner's standing rule, 2026-12-11)

Every push needs photo proof — a rendered frame (or a behavior
screenshot) attached to the pre-push report and verified first-hand
at the gate before the PASS verdict. A non-visual phase proves its
behavior with a frame of the behavior in-game (or the suite
evidence) rather than skipping the photo. **No photo, no push word.**
This rule has caught real defects the suite missed (a refusal toast
rendered behind the pause panel was found by the mandatory frame,
not by a test).

## The landing gate

- The builder produces a **twin**: a single commit whose diff against
  the *target branch's remote parent* — measured via the GitHub API
  compare, never against a local lineage parent — is exactly the
  phase's files.
- The **pre-push report** goes to the District Manager: twin hash,
  file list, diff stat, suite count, census, the photo, and the
  remote base SHA it was measured against.
- The gate (Astro/Co-founder seat) re-reads the tip and the compare
  first-hand and issues the verdict; the District Manager issues the
  **push word** naming the twin and the expected landed count.
- A voided push word is not a control until the builder acknowledges
  the void; if a wrong twin lands anyway, remedies build **forward**
  (a follow-up cycle) — never force-push, never rewrite.
- After landing, an **independent verification** runs on the landed
  commit (fresh clone, full ritual, suite + census) before the phase
  is called closed. The builder does not self-verify landings.

## Other standing rules that shape the code

- **UI: no scrolling by default** — everything fits on screen.
  Scrolling exists only where the owner explicitly approved it (the
  Deep Tree canvas, the Settings panel, building queue screens, the
  carousel mode phase, the level editor's pan/zoom canvas).
- **16-bit SNES pixel-art style is locked.** No zips unless the owner
  asks.
- **Testing on the owner's computers is prohibited** (2026-10-17,
  until lifted): all verification runs in VMs. Real two-peer and
  real-controller legs are therefore *hardware-held* — documented as
  such, never claimed proven from VM evidence. Scoped exceptions are
  granted per session by the owner and are spent when used.
- **Cold-cache verification:** any verification of world
  spawn/continue behavior must exercise the empty-WorldCache case
  explicitly; warm-cache-only checks mask a known fall-through class
  (see [07](07-act2-and-the-train.md) §6).
- **Spec discipline:** specifications are written by the Co-founder
  seat; dispatches and restatements are drawn from the governing spec
  file itself, never from summaries. Design forks are decided by the
  owner; his one-line rulings are complete decisions and are executed
  as scoped.
- **Staffing (since 2026-12-15):** a single builder (Build Engineer 1)
  works the queue; the District Manager routes and issues push words;
  gate verification stays with Astro. Other seats reactivate only on
  the owner's word. (This documentation commission is such a scoped
  reactivation.)
- **Repository creation** on the owner's GitHub account always
  requires his explicit permission first — capability is not standing
  authorization. (This documentation repository was created under his
  2026-12-23 ruling.)
- Finished work items on the studio's task board are marked
  **completed, never deleted**.

## Releases

Test releases are published from the working branch with a new
release page per release (tag form `test-update-1.1-YYYYMMDD`). The
owner's PC staging copy is restaged to the branch tip only when the
active queue completes — never mid-queue, never over a game session
he is actively running.
