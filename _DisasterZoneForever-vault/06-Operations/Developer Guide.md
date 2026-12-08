---
tags: [operations, dev]
updated: 2026-12-08
---

# Developer Guide

> [!summary] In 30 seconds
> **How to set up, test, change and release the addon.**
> - Forever = vanilla at level 60 on the retail (12.x) engine: no addon combat log, secret health / power / instance mob names, no addon messages in boss pulls. Never assume TBC or Classic Era.
> - Upstream: full-history fork of [tsumilo/DisasterZone-dev](https://github.com/tsumilo/DisasterZone-dev) (TBC Anniversary, Interface 20506); its `dev/docs/` describe that original.

> [!abstract]- For AI agents
> - From the root README 2026-11-10 (README = player install guide). Baselines: [[Linux Dev Setup]] only.
> - Related: [[Testing with Forever Data]] · [[Adding a Feature]] · [[Adding a Forever Raid]] · [[Code Map]]

## What the addon covers

**Forever-only: only Forever data ships.**
- Dungeon, crafted, reputation, PvP items, consumables, blessings, totems, seasons (not TBC phases), raids opening 9 December 2026 (Barrow Deeps 10, Hyjal Summit 20, Onyxia's Lair 40).
- Hidden for now: gear sim, My Log, Raids > Strategies, meters, boss mods. Work: [[Work.base|Work]].

## Layout

```
addon/DisasterZone/          the addon (Lua 5.1); README.md is the player guide
addon/DisasterZone_Rooms/    3D room data, load on demand (Karazhan Chess uses it)
addon/DisasterZone_<Game>/   game packs: Azeromon, Bingo, Chess, HoldTheLine (dev/docs/GAME_PACKS.md)
dev/
  tools/       check.py (static checker), harness.py + wowmock/ (the Lua 5.1 mock client, with a Forever
               profile), release.py + patchlib.py (releases and signed in-game updates), README.md
  tests/       the test suites: tests/<area>/test_*.py; tests/forever/ runs against the Forever profile
  tf_e/        run_all.py (runs the suites in parallel; output in tf_e/<name>/, git-ignored)
  generators/  the data generators; gen_forever_*.py build the shipped Forever data
  fixtures/tbc/  the upstream TBC data, used only by the upstream tests
  probe/       DZProbe, the small addon that records what the real Forever client does
  docs/        upstream design docs (TBC original): SPEC.md and addenda, HOTPATCH.md, GAME_PACKS.md, research/
  install_forever.sh   copies the working copy into the Forever client
launcher/      the DisasterZone Launcher and the Discord bot server (Rust, Tauri); see launcher/README.md
_DisasterZoneForever-vault/   project docs (Obsidian)
```

## Setup on Linux (once, or after deleting `dev/luaenv`)

**Source of truth: `06-Operations/Linux Dev Setup.md`.** In short, from `dev/`:

```bash
python3 -m venv luaenv
luaenv/bin/pip install -r requirements.txt                          # lupa 2.8 (real Lua 5.1 inside Python)
luaenv/bin/pip install numpy==2.5.3 pillow==12.3.0 shapely==2.1.2   # some suites need these
mkdir -p luaenv/Scripts && ln -s ../bin/python luaenv/Scripts/python.exe   # run_all expects this path
export DISASTERZONE_ADDON_DIR=$PWD/../addon/DisasterZone
export DZ_SLOT_DIR=$PWD/.slots
```

Set both variables per shell. Never `DZ_NATIVE_CACHE` at `/tmp` (GBs).

### Windows

> [!info]- Windows (untested by us)
> Upstream: `addon/DisasterZone` junction into AddOns, `luaenv\Scripts\python.exe`, `run_all` forking in WSL (`dev/tools/wsl/README.md`). Junctions into `_forever_\Interface\AddOns` should work. Delete junctions only with `rmdir` (recursive deletes follow them).

## Everyday commands

**From `dev/`, variables set.**

| What | Command |
|---|---|
| Static check (syntax, stray globals, unknown APIs) | `luaenv/bin/python tools/check.py -q` |
| Test suites (only what your change can affect) | `luaenv/bin/python tf_e/run_all.py` |
| What that would run, and why | `luaenv/bin/python tf_e/run_all.py --dry-run` |
| Every suite, no skipping | `luaenv/bin/python tf_e/run_all.py --all -j 12` |
| Patch suites (they cannot fork) | `DZ_FORK=0 luaenv/bin/python tf_e/run_all.py patch tests/patch/ --all` (first argument = output folder) |
| Fail fast while fixing | `luaenv/bin/python tf_e/run_all.py -x` |
| One suite | `luaenv/bin/python tests/forever/test_forever_raids.py` (add `-k name` for matching cases) |
| The Forever suites | `luaenv/bin/python tests/forever/test_<name>.py` (profile, Deadmines replay, names, professions, raids, keys, secrets, content) |
| Harness self-test | `luaenv/bin/python tools/test_harness_selftest.py` |
| Install into the Forever client | `./install_forever.sh` (add pack names, e.g. `Bingo Chess`; `--remove` takes them out; `WOW_DIR` sets the client) |

> [!info]- Mock client
> Docs (World / Client, guild and raid simulation, loot, `/roll`, relogs): `dev/tools/README.md`. Forever client: `Client(w, name, forever=True)`; see `06-Operations/Testing with Forever Data.md`.

### Tests today

- 311 suite files, 71 areas (2026-12-08) in `dev/tests/`; 23 in `tests/forever/` (Forever profile). Long ones sharded.
- Upstream suites mostly use TBC fixtures (`dev/fixtures/tbc/`): engines (council, BiS, raid plans), not content.

### How run_all stays fast

> [!info]- How run_all stays fast
> - **Only what changed:** `dev/.testmap/` (git-ignored) records what each suite touched; `run_all.py` skips unchanged ones. Function edits rerun callers; top-level code reruns every loader (keep it to table set-up). `--all` before a release.
> - **Fork per case:** `r = setup()` once, `tools/forkrun.py` forks each case; shared world-building first.
> - **Bytecode cache:** `dev/.luacache/` (`DISASTERZONE_NO_BCCACHE=1` = off).
> - **Scheduling:** longest first (`tf_e/timings.json`), sharded, one machine-wide slot pool (`DZ_TEST_SLOTS`, default CPU count minus 8, clamped 2-12).

## Making a change

1. Feature branch (never straight to `main`); edit `addon/DisasterZone/`.
2. `tools/check.py`, `tf_e/run_all.py`; a test per bug fix (Forever: `forever=True` suite).
3. `dev/install_forever.sh`; in game `/reload` (TOC change: restart).
4. New Lua file: `tools/release.py guards add` (line-1 guard).
5. PR, merge to `main` after checks; update the vault (changelog, decisions, board, code map).

**Mock fidelity:** when the real client disagrees with the mock, fix the mock first, then the addon. Check APIs against Gethe `wow-ui-source` (branch `forever`) or the real client.

## Releasing

**`release.py full` = release zip; `release.py patch` = signed in-game update (Lua only; `dev/docs/HOTPATCH.md`).**

```mermaid
flowchart LR
    T["run_all --all + DZ_FORK=0 patch suites"] --> F["release.py full"]
    F --> Z["dist zip"] --> G["GitHub release, Latest"]
    T --> P["release.py patch"] --> U["in-game update (/dz update)"]
    P --> UZ["release.py update-zip"] --> G2["GitHub release v-version, Latest"]
```

> [!info]- Detail: today's rules
> - `release.py full` writes and checks `dist/DisasterZone-<version>.zip` (addon, `DisasterZone_Rooms`, packs; never `DisasterZone_Bridge`). Full release, **Latest** (README's `/releases/latest` skips pre-releases); notes `dev/releases/<version>.md`.
> - Versions from 0.1.0 (test 0.x, go-live 1.0.0); never 1.5.5 (`Util.PRE_FOREVER_VERSION`, pre-0.1.0 label). `dev/releases/` = ours; TBC's (0.10.0 ... 1.5.5) in `dev/fixtures/tbc/releases/`. `full` refuses a recorded version.
> - In-game updates on since 0.2.3 (`Core/PatchKey.lua`; addon and `release.py` refuse TBC keys); base-release members use `/dz update`.
> - `release.py update-zip` writes `dist/DisasterZone-<update version>.zip`: base zip + update files, TOC Versions raised, base build id kept. Refuses a mismatched source; needs the base zip in `dist/`. Release `v<version>`, Latest.
> - Before any release: `tf_e/run_all.py --all` plus patch suites with `DZ_FORK=0`.

## Launcher

**`launcher/`: launcher (Tauri 2, Rust), Discord bot server; not covered.** Tests: `cargo test` in `launcher/proto`, `launcher/server`, `launcher/src-tauri`.
