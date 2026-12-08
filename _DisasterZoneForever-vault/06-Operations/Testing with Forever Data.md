---
tags: [operations, testing, forever]
updated: 2026-12-08
---

# Testing with Forever Data

> [!summary] In 30 seconds
> **Real-client recordings drive the mock and replays.** Set-up: [[Linux Dev Setup]]. Facts: [[Forever Client Facts]].

> [!abstract]- For AI agents
> - Never hand-edit `dev/tools/wowmock/forever_facts.lua` (generated); behaviour: `dev/tools/wowmock/forever.lua`.

## The loop

```mermaid
flowchart LR
    P["Play with DZProbe"] --> R["read_probe.py"]
    R --> J["results/DZProbe-*.json"]
    J --> M["mock_facts.py"] --> F["forever_facts.lua (mock profile)"]
    J --> X["export_replay.py"] --> FX["tests/forever/fixtures/*.json"]
    F --> S["dev/tests/forever/ suites"]
    FX --> S
```

> [!info]- Commands
> 1. `dev/probe/install.sh`; play boss pulls; log out; `python3 dev/probe/read_probe.py`.
> 2. `python3 dev/probe/mock_facts.py` (newest run) rewrites `forever_facts.lua`.
> 3. `python3 dev/probe/export_replay.py dev/probe/results/RUN.json dev/tests/forever/fixtures/NAME.json --name "..."`.
> 4. `luaenv/bin/python tests/forever/test_forever_profile.py`, `test_deadmines_replay.py` (or `tf_e/run_all.py --all` with `tests/forever/`). Commit `forever_facts.lua` and the fixture; the probe dumps in `dev/probe/results/` are not kept.

## The Forever profile (`Client(w, name, forever=True)`)

| Measured on the client | In the mock |
|---|---|
| 1.60.1 / Interface 16001, `WOW_PROJECT_ID` 18, level cap 60 | `GetBuildInfo`, project ids, expansion 0 |
| ~45 old globals missing (`GetSpellInfo`, `UnitBuff`, `GetItemInfo`, talents, trade skills) | removed; C_ replacements present, so `Core/Compat.lua` shims them |
| `CRAFT_SHOW`, `LEARNED_SPELL_IN_TAB` gone | registering errors; `C_EventUtils.IsEventValid` false |
| Combat log forbidden for addons | registering it records an `ADDON_ACTION_FORBIDDEN` error (`__MOCK.forbidden`) |
| Boss pull: `ENCOUNTER_START`, then Encounter + Chat restrictions on; off again before `ENCOUNTER_END` | same order, `ADDON_RESTRICTION_STATE_CHANGED`, `C_RestrictedActions`, `__MOCK.restriction_log` |
| Addon messages refused during a pull (`AddOnMessageLockdown` 11) | `SendAddonMessage` returns 11, sends nothing; `__MOCK.lockdown_refused` |
| `UnitHealth` / `UnitHealthMax` / `UnitPower` / `UnitRangedDamage` secret; NPC target name/GUID secret in instances; a secret keeps its type ("a secret number value") | secret values: no arithmetic, no comparison, concat gives a secret; `issecretvalue`; `type()` / `tonumber()` answer like the client |
| Auras unreadable in combat | `C_UnitAuras.GetAuraDataByIndex` errors while the Combat restriction is on |
| No `OnTooltipSetItem` | `TooltipDataProcessor.AddTooltipPostCall` instead |
| `Frame:SetPropagateKeyboardInput` protected in combat (ADDON_ACTION_BLOCKED) | blocked in combat, recorded (`__MOCK.blocked`) |
| Retail profession window: `C_TradeSkillUI` (`GetAllRecipeIDs` lists learned and unlearned), `C_SkillInfo`; no `GetTradeSkill*` / craft window | both over the mock's `M.tradeskill` / `M.skills`; rows take `learned = false` |
| Names are first name + surname: `UnitName` -> `"Name", "Surname"`, roster `"Name Surname"` (no realm) | a client named "Name Surname" gets the same; `RegionalUniqueNamesEnabled()` true |

**Not modelled yet** (probe round 2): raid roster secrecy, `GetRaidRosterInfo` name form, master loot hand-out, battlegrounds (PvPMatch).

## Replays

| Fixture | Recorded | What it covers | Suite |
|---|---|---|---|
| `deadmines-2026-11-08.json` | 2026-11-08, a level-17 character, full clear | 9 pulls (3 wipes), combat, zoning, Encounter/Chat restrictions | `test_deadmines_replay.py` |

> [!info]- How a replay runs
> Five clients; gaps cut to 4 s; a message over ChatThrottleLib's burst at each pull; power, health, aura, cast events. Loot rolls not yet: [[replay-real-forever-sessions|Replay real Forever sessions]].

## What it has caught

**Four bugs, reproduced, fixed.**

> [!info]- The four
> - 2026-11-08: multi-part messages lost parts at pulls (153 per clear); `Core/Comm.lua` now pauses ChatThrottleLib ([[Decision Log]]).
> - 2026-11-08: GM twice on Members (`UnitName` lacks the surname); `Util.UnitNameRealm`; `test_forever_names.py` (0/5 before).
> - 2026-11-09: secret-number errors (resource bar 2,693x, shot timer), hidden by `tonumber(secret) or 0`; mock answers `type()` / `tonumber()` like the client.
> - 2026-11-09: ADDON_ACTION_BLOCKED, `SetPropagateKeyboardInput`, Atlas in a fight. Mock blocks it; `test_forever_keys.py` opens pages in combat.
