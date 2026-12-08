---
tags: [operations, forever, raids]
updated: 2026-12-08
---

# Adding a Forever Raid

> [!summary] In 30 seconds
> **The planner offers only raids in `addon/DisasterZone/Data/ForeverRaids.lua`; sync refuses unknown keys.**
> - No game raid list: Encounter Journal empty, group finder only after release.
> - **Never rename a shipped key** (saved raids, sync use it).

## New raid or missing instance id

```mermaid
flowchart LR
    A["Zone in, ideally pull a boss"] --> B["/dz raiddata"]
    B --> C["Paste NEW lines into raids"]
    C --> D["test_forever_raids.py"]
    D --> E["Release: members get it with the update"]
```

> [!info]- Steps
> - `/dz raiddata` per raid seen, e.g. `NEW { key = "?", name = "Molten Core", short = "?", size = 40, level = 60, instanceID = 409, bosses = 1 },`; bosses pulled (encounter id, name); finder activities (`[Raids]` / `[Dungeons]`).
> - `(not in the list)`: missing from the file, raid category only (dungeons are not flagged). 2026-11-09: Upper Blackrock Spire `[Dungeons]`, 10 players, map 229 (ignore).
> - `-- (in the list: set its instanceID)`: copy into `instanceID` (`nil`).
> - Paste into `raids` in `Data/ForeverRaids.lua` (lower-case `key`, `short` name); run `luaenv/bin/python tests/forever/test_forever_raids.py` (update expected list).

## Today's list

| Key | Raid | Size | Level | Instance id | Bosses | Opens |
|---|---|---|---|---|---|---|
| `barrow` | Barrow Deeps | 10 | 60 | unknown yet | 8 | 2026-12-09 |
| `hyjal` | Hyjal Summit | 20 | 60 | unknown yet | 13 | 2026-12-09 |
| `ony` | Onyxia's Lair | 40 | 60 | 249 (classic) | 1 | 2026-12-09 |

> [!info]- Sources
> Sizes, bosses: Blizzard's announcement per method.gg, timesaver.gg, mmonster.co (2026-11-08). Loot, BiS, Atlas data: card "Forever content data".
