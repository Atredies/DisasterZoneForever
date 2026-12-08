---
tags: [overview]
updated: 2026-12-08
---

# Project Overview

> [!summary] In 30 seconds
> **Goal: all of DisasterZone for <Casual Disaster> working on WoW Forever by the first raids, 9 Dec 2026.**
> - More: [[Deep Dive Synthesis]].

```mermaid
flowchart LR
    A["Fork the original 1-to-1"] --> B["Core/Compat.lua + Interface 16001 TOC"]
    B --> C["Mock client ported to 1.60.1"]
    C --> D["TBC content data swapped for Forever data"]
    D --> E["Planned: combat features on C_DamageMeter, C_EncounterTimeline, C_SwingTimer"]
```

> [!info]- Detail
> - Scope: loot council, soft reserves, raid plans, sign-ups, attendance, audit, roles, polls, recruitment, strategy boards, boss mods, meters, Atlas/BiS, games. Not `launcher/` (launcher, bot).
> - Users: GM sets council, rules; officers manage raid leaders; raid leaders run raids, per-raid council; members keep BiS, sign up.
> - No addon combat log (`Core/Compat.lua`). Planned on `C_DamageMeter`, `C_EncounterTimeline`, `C_SwingTimer`; only `C_SwingTimer` used yet ([[Architecture Overview]]).
