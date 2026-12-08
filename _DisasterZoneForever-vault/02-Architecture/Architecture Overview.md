---
tags: [architecture]
updated: 2026-12-08
---

# Architecture Overview

> [!summary] In 30 seconds
> **The original's architecture carries over; a Forever layer sits under it.**
> - Layers and their deep-dive reports: table below (`09-Reference/Deep Dive/`).
> - Forever additions: see the last section.

> [!abstract]- For AI agents
> - Owns: the layer map and where each layer is documented.
> - Related: [[Deep Dive Synthesis]], [[Code Map]], [[How Sync Works]].

```mermaid
flowchart TB
    TOC["TOC, Interface 16001"] --> Compat["Core/Compat.lua"]
    Compat --> Core["Core: boot, modules, persistence"]
    Core --> Comm["Core/Comm.lua: sync, lockdown hold"]
    Core --> Lead["Roles and leader features"]
    Core --> Data["Game data (generated)"]
    Lead --> UI["UI framework"]
    Data --> UI
    Mock["dev/tools/wowmock, 1.60.1 profile"] -. tests .-> Core
```

| Layer | Report | Upstream docs |
|---|---|---|
| Boot, modules, persistence, comms protocol | `DZ Deep Dive 01-core-framework` | `dev/docs/SPEC.md`, `MODULES.md`, `ARCHITECTURE_PLAN.md` |
| Roles and leader features | `DZ Deep Dive 02-roles-and-leadership` | `SPEC_ADDENDUM_*`, `groups/`, `reserves/`, `EVENTS.md` |
| Game data and generators | `DZ Deep Dive 03-game-data-and-content` | `dev/generators/` |
| Test harness, mock client, run_all | `DZ Deep Dive 04-testing` | `dev/tools/README.md` |
| In-game updates | (no report) | `dev/docs/HOTPATCH.md` |
| UI framework and the WoW API surface | `DZ Deep Dive 07-ui-and-api-surface` | `dev/docs/research/api.md` |

## Forever-specific architecture

**Mostly built; this section said "planned" until 2026-12-08.** Checked against the code that day:

| Item | State |
|---|---|
| `Core/Compat.lua`: capability flags, same-shape wrappers for both clients, secret-safe reads, `Compat:InChatLockdown()` | built |
| Send queue holding addon messages during lockdown | built, in `Core/Comm.lua` (`Comm:SendOrHold`), not Compat |
| A Forever TOC with `## Interface: 16001` | built |
| Mock client (`dev/tools/wowmock`) 1.60.1 profile: retail loot list, `TooltipDataProcessor`, the lockdown send result, secret values | built |
| Per-client Blizzard frame-name lists in Compat; `C_EditMode` in the mock | not found in code |
| Combat features rebuilt on `C_DamageMeter`, `C_EncounterTimeline`, `C_SwingTimer`, or dropped | only `C_SwingTimer` used so far; pages without Forever data hidden ([[Developer Guide]]) |
