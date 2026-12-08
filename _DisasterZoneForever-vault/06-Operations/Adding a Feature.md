---
tags: [operations, how-to, forever]
updated: 2026-12-08
---

# Adding a Feature

> [!summary] In 30 seconds
> **Seven steps from idea to release on WoW Forever, plus a worked example: who is saved (IDed) to a raid, like Nova Instance Tracker.**
> - Read [[How Sync Works]] and [[Forever Client Facts]] first.
> - Forever = retail 12.x engine, vanilla content: TBC and Classic Era answers are often wrong.

> [!abstract]- For AI agents
> - Owns: the feature recipe and its security rule.

## The recipe

```mermaid
flowchart TD
    A["1. Grep what exists"] --> B["2. Check the API on Forever"]
    B --> C["3. Module in Core/ (+ UI/)"]
    C --> D{"4. Synced?"}
    D -- "mine only" --> SV["SavedVariables (ns.db)"]
    D -- "guild" --> CM["Comm message type"]
    D -- "many must agree" --> DS["DigestSync"]
    SV --> E["5. UI toolkit"]
    CM --> E
    DS --> E
    E --> F["6. Tests on the mock"]
    F --> G["7. Ship"]
```

1. **Exists?** About 460 files: grep first; many "new" features are half there (the example is). See [[Code Map]].
2. **Forever data:** verify in Gethe `wow-ui-source`, branch `forever`; secret values via `Core/Compat.lua`; unconfirmed = UNVERIFIED until checked in game.
3. **Where:** one `Core/` file (data, logic), plus `UI/` for a screen; `ns:NewModule("Name")`, `OnInit` / `OnLogin`; in `DisasterZone.toc` after `Core/Compat.lua`, `Core/Constants.lua`.
4. **Sync:** local `ns.db` (SavedVariables); guild `Core/Comm.lua`; agreed records `Core/DigestSync.lua`. **Believe the actual sender, never a payload name.**
5. **UI:** `ns.UI`, `ns.Style`; names from `Util.UnitNameRealm` (Forever surnames).
6. **Tests:** a mock suite in `dev/tests/` (`forever=True`); `tools/check.py -q`, `tf_e/run_all.py --all` ([[Linux Dev Setup]]).
7. **Ship:** feature branch, PR, merge to `main` after the full run; vault (Changelog, Decision Log, Code Map, card); next zip (`release.py full`, [[Developer Guide]] > Releasing).

> [!info]- Detail: steps 2-6
> - **API:** `git clone --depth 1 --branch forever`; grep incl. `Blizzard_APIDocumentationGenerated` (marks secret returns). Secret: health, power, cooldowns, NPC name / GUID in instances, raid marks, chat text in a boss pull; read via `Plain`, `IsSecret`, `CanAccess`, helpers. Renamed globals: a shim in `Compat.lua` (SHIMS), no second code path.
> - **Events:** `ns:RegisterEvent` (errors to the Feedback sheet; unknown events skipped), own frames only if needed.
> - **Messages:** prefix per traffic kind; small status rides a hello / profile message. DigestSync: revisions, tombstones, digest catch-up.
> - **Writers:** self-records only from their owner; role records only from a current holder (officer, raid planner, council, GM: `Guild:IsOfficer`, `Guild:IsRaidPlanner` and friends). Hostile test (forged message refused): `dev/tests/forever/test_forever_authority*.py`.
> - **Pulls:** send via `Comm` or `Comm:SendOrHold`. Index-sent lists (the n-th raid): **only ever append**.
> - **UI:** `tools/check.py` flags literal colours, font sizes, home-made helpers.
> - **Tests:** mock `dev/tools/wowmock`; multi-member: a `World` with several `Client`s; go-live scenarios in `dev/tests/golive/`.

## Worked example: who is saved to a raid

**Goal: planner and Groups board show which members (and characters) are saved to Onyxia's Lair, Hyjal Summit or Barrow Deeps this week, and the reset.** Nova: per account; ours: per guild. Card: [[raid-lockouts-who-is-saved|Raid lockouts: who is saved]].

> [!info]- What exists already (2026-11-09)
> - `Core/DungeonRuns.lua` `ScanSaved` (~line 619): `GetNumSavedInstances` / `GetSavedInstanceInfo` on `UPDATE_INSTANCE_INFO`, `RequestRaidInfo` (~line 3255), into `GK.saved[raidKey] = { untilT, done, total }`.
> - Groups profile message `DRP` (guild channel, prefix "run") carries `rs`: `GK.raids` indexes of the sender's saved raids (Groups board uses it).
> - Forever raid list: `Data/GroupKinds.lua` (`BarrowDeeps`, `HyjalForever`, `Onyxia`).
> - All three are old globals on Forever (Blizzard's `RaidFrame.lua` / `RaidInfoFrameSocialView.lua`); `UPDATE_INSTANCE_INFO` in the API docs.

> [!info]- What is missing (7 items)
> 1. **Lockout to raid:** `ScanSaved` uses `ItemDB:ItemKeyOf(instanceId)`. Barrow Deeps, Hyjal Summit ids unknown until 2026-12-09 ([[Adding a Forever Raid]], `/dz raiddata`). With ids in `Data/ForeverRaids.lua`, check the raid meta maps them; else match `ForeverRaids` id, then name (as the dungeon branch does with `SAVED_WORDS`). UNVERIFIED: Onyxia still 249.
> 2. **Alts** (Members main / alt link): keep each character's last login report with `untilT` in Groups peer data (like `peer.saved` / `savedUntil` for dungeons), so offline alts show saved; drop after `untilT`.
> 3. **Boss progress:** from `numEncounters`, `encounterProgress` ("saved, 3 of 8 bosses"); send `done` / `total` with `rs` (optional `DRP` field, old clients ignore). `GetSavedInstanceEncounterInfo` not in the Forever UI source: UNVERIFIED, probe.
> 4. **Showing:** raid planner (`UI/RaidPlanUI.lua`) "Saved (3/8)" tag per sign-up if saved and the raid is before the reset; Groups board "Saved" + count + reset day; optional "Lockouts" view per raid (Nova's main window), a row per character.
> 5. **Security:** own lockouts only; `DRP` keyed by sender; never "for" another player.
> 6. **Forever:** lockouts not secret. `RequestRaidInfo` out of combat (login, after an encounter, planner open; debounced). Sent with `SendProfile`: no extra traffic.
> 7. **Tests:** mock has `GetSavedInstanceInfo` / `RequestRaidInfo` (`dev/tools/wowmock/game.lua`). Cases: saved to Onyxia shows in another's planner; offline alt until reset; forged `DRP` changes nothing; gone after reset.
