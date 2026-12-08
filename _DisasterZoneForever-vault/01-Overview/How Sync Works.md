---
tags: [overview]
updated: 2026-12-08
---

# How Sync Works

> [!summary] In 30 seconds
> **No server: the copies share events, polls, raid plans and BiS lists peer to peer.**
> - Hello, catch-up, live pushes; higher revision wins.
> - Forever holds messages during a boss pull.

> [!abstract]- For AI agents
> - Summarizes `DZ Deep Dive 01-core-framework` > "Comms protocol" (09-Reference).
> - Related: [[Adding a Feature]]. Update with `Core/Comm.lua`.

## No server: the addons talk to each other

**`Core/Comm.lua` (AceComm + ChatThrottleLib) over hidden channels: GUILD, RAID, PARTY, WHISPER.**

> [!info]- Detail: transport
> Serialized, compressed, about 16 prefixes (one per traffic kind). Outsiders dropped before decoding.

## The sequence

**Hello, catch up, go live.**

```mermaid
sequenceDiagram
    participant N as Newcomer
    participant G as GUILD
    participant M as Member with other data
    N->>G: HELLO 8-20 s after login
    G->>M: HELLO
    M-->>N: what exists (random delay)
    N->>M: whisper: missing records only
    M-->>N: records
    Note over N,M: then edits push live
```

> [!info]- Detail: the six rules
> 1. **Hello:** version, BiS revision, a hash per dataset (events, polls, raid plans, prized items, raid leaders, blacklist, guest notes, Discord links...).
> 2. **Catch-up:** the delay stops 30 replies at once.
> 3. **Conflicts:** ties by a fixed hash rule; tombstones stop deleted events coming back.
> 4. **Owned data:** a BiS list has one writer; the council swaps copies every 10 minutes. Raid leaders, blacklist: one revision in the HELLO.
> 5. **Trust:** local roles (rank 0 = GM, officers by rank, raid leader and master looter from the roster, synced council and raid-leader lists), checked per message.
> 6. **Updates:** signed, gossiped on `CDLp1..4`; on since 0.2.3 (`Core/PatchKey.lua`, `/dz update`).

## What Forever changes

**Boss pulls block sending (`AddOnMessageLockdown`); `Comm` holds and flushes after (`Compat:InChatLockdown()`).**

> [!info]- Detail: limits and open question
> - Of 40 GUILD messages in a burst, 9 went out; ChatThrottleLib paces it ([[Probe Findings 2026-11-08]]).
> - Open: roster names secret in raids would break role checks. Probe round 2, before 2026-12-09.

## Not the same thing: the Discord bridge

**`DisasterZone_Bridge` (with launcher and bot server, `launcher/`) is a separate Discord path.**
