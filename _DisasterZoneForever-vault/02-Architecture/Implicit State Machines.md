---
tags: [architecture, state-machines]
updated: 2026-12-08
---

# Implicit State Machines

> [!summary] In 30 seconds
> **No transition tables: each lifecycle is a status string or flag on a record, moved locally and by addon messages. Twelve machines in our own code; eight issues found, all eight fixed 2026-11-12.**
> - Guards: state checked first (`if ses.state ~= "open" then return end`), remote writers by role, merge by revision; some states derived on read (event occurrences, polls, raid sign-up blocks), the safest form.
> - Risks: **one transition written in several places** (drifted) and **side processes ignoring their parent** (Invite & sort after a cancelled raid; handover dropping the host role on a failed send).
> - File:line refs date from 2026-11-12; the fixes moved code since.

> [!abstract]- For AI agents
> - Scope: `addon/` (Core, UI, Chess); not `dev/thirdparty`, libraries, the launcher.
> - File:line refs are a dated record: re-read the code before relying on one.

## The twelve machines (as of 2026-11-12)

| Machine | Lives in | States | Issues |
|---|---|---|---|
| Loot roll session | `Core/Roll.lua:325-355` | queued, open, closed, awarded, cancelled (+ given / looted / via / lootPrev / lootOther) | Award transition written 3 times (low, was medium); demo toggle cancels only locally (low, reproduced); awarded can go back (by design) |
| Event run | `Core/EventEngine.lua:98, 1760-1846` | ready, live, done, cancelled | None: each transition is guarded |
| Live event host role | `Core/EventLive.lua:558-640, 1122-1170, 1406-1425` | hosting, watching (seen), handed over, taken over, forgotten | HandOver drops the role without checking the send (medium, reproduced) |
| Event occurrence | `Core/Events.lua:1046-1056` (derived) | planned, live, done, cancelled, missed | None |
| Raid (planner record) | `Core/RaidPlan.lua:1198-1240, 3830-3870` | scheduled, cancelled (x), restored, deleted (del), series stopped (u), series cancelled | Invite & sort not stopped on cancel / remote delete (medium, reproduced); series cancel hides past weeks too (low) |
| Raid sign-up | `Core/RaidPlan.lua:148, 2399-2416, 3989-4152` | A, T, B, X; overlays declined (rj), removed (rm, by rev), lock / request, blacklist, level, guest | SignUp and SignUpFor duplicate the guard chain and have drifted (medium, reproduced); UI repeats the 6 h cut-off 13 times (low) |
| Invite & sort run | `Core/RaidInvite.lua:233-300, 340-401, 464-476` | idle, inviting, sorting, waiting for combat; persisted across /reload | Follows group and session, not the raid's own state (see Raid) |
| Reserves list | `Core/Reserves.lua:331-380, 598-628, 657, 720-768` | none, open (o), closed (o = false, cl), cleared, foreign mirror | Former host still accepted as writer (low) |
| Chess game | `DisasterZone_Chess/Chess.lua:10, 232, 411-700, 724-739` | invited, asked, active, over | Ladder result and "resign" result accepted from one side unchecked (low, reproduced) |
| Feedback item | `Core/Feedback.lua:67-68, 962-993, 1307-1335` | open, planned, done, exists, notnow, dup, removed | Any-to-any by staff (fine); changelog forces done over removed (low) |
| Patch download slot / Boot | `Core/Patch.lua:729-736, 840-960`; `Core/Boot.lua:146-244` | open, verifying, done (reset on blame); Boot: none, off, base, bad, malformed, rejected, applied, safemode, dormant | None: `dl ~= mine` guards every async job, Boot is set once per load |
| Poll | `Core/Polls.lua:606` (derived) | open, closed (by `cl` time), removed (del) | None |

## Loot roll session

**`state` on the session table; memory-only.**

```mermaid
stateDiagram-v2
    [*] --> queued: mine
    [*] --> open: remote
    queued --> open: queue advance
    open --> closed: timer or RE
    open --> cancelled: clash or RE x
    closed --> awarded: Finish, MarkAwarded, OnRollWin
    open --> awarded
    awarded --> closed: ReclaimLoot
    awarded --> queued: ReclaimLoot
```

> [!info]- Detail: lines, triggers, issues
> - `Core/Roll.lua:330` (remote, `open`), `:351` (mine, `queued`); open `:660`; `CloseSession :567`; `CancelSession :578`, `:2562`; `Finish :1948`, loot message `MarkAwarded :2210`, remote RW `OnRollWin :2764`; reclaim by explicit award `ReclaimLoot :1845-1863`.
> - Triggers: starter, council / master looter (role-checked), loot chat line, group changes (`:2831`), demo toggle (`:2807`).
> - **Low (was medium): award written three times.** `Finish`, `MarkAwarded`, `OnRollWin` each write a different subset of `state, winner, given, via, looted, lootPrev, awardedBy, awardedAt, awardTs, reason, final` (MarkAwarded leaves `awardedBy`, `awardTs` nil, `reason` untouched; only Finish clears `prized`). Maintenance risk; no wrong award or ledger entry found.
> - Low: `OnDemoToggled` (`:2807-2826`) sets `cancelled` without `CancelSession` or RE: open elsewhere until their timer, then awardable (reproduced).
> - Low: an unawarded closed roll is gone after /reload (the ledger keeps the record).

## Event run

**`st.phase` (`Core/EventEngine.lua:98`); every transition checks the phase, `Wrap` closes asks and timers. No issues.**

```mermaid
stateDiagram-v2
    [*] --> ready
    ready --> live: Run Start 1760
    live --> done: Run End 1827
    ready --> cancelled: Run Cancel 1837
    live --> cancelled: Run Cancel, or calendar cancel while I host
```

`ready` > `live` (`Run:Start :1760`) > `done` (`Run:End :1827`); `Run:Cancel :1837`. Calendar cancel while hosting: `Core/EventLive.lua:2112`.

## Live event host role

**Spread over clients: `hosting[occId]` (mine), `seen[occId]` (another's).**

```mermaid
stateDiagram-v2
    [*] --> hosting: start or Resume 558
    hosting --> watching: HandOver 617
    watching --> hosting: CheckTakeover 1406, after silence
    watching --> watching: OnState, newer state
    hosting --> watching: OnState, another host's newer state (StateNewer)
    hosting --> forgotten: 10 minutes after the end
    watching --> forgotten
```

> [!info]- Detail: race rule and the HandOver issue
> - Start; `Resume` (`:558`) after takeover or reload; `HandOver` (`:617`); `OnState :1122-1150` (race rule `StateNewer`); `CheckTakeover :1406` in name order; forgotten `:1369`.
> - **Medium: `HandOver` ignores whether its EVS went out:** clears `hosting[occId]`, writes `seen` after `Send(...)` (`:627-630`) unchecked. `Send` is false in demo mode, before the guild is known after /reload, or for oversized state; then nobody hosts until takeover resumes an older state. Reproduced: `HandOver` true, no host for about 90 s, then the first entrant by name, not the player Gina picked.

## Event occurrence

**Derived on read by `Events:OccState` (`Core/Events.lua:1046`), never stale. No issues.** Order: `cancel` flag, saved result (done or cancelled), live per EventLive, missed after 6 h, else planned.

## Raid (planner record)

**Series (S) plus override (E); `Trusted` checks writers on merge.**

```mermaid
stateDiagram-v2
    [*] --> scheduled
    scheduled --> cancelled: x
    cancelled --> scheduled: edit with x = false
    scheduled --> deleted: del tombstone
    scheduled --> seriesStopped: u, StopRepeating
    scheduled --> seriesCancelled: s.x
```

> [!info]- Detail: lines and issues
> - `cancelled` from `x` (`Core/RaidPlan.lua:1205, 1234`); `del` `:3851`; `u` `StopRepeating :3860`; series `x` dropped (`ViewOccurrence :1213`); undo by `x = false` (`:3778, :3825`).
> - **Medium: Invite & sort ignores the raid.** `DeleteRaid` stops it (`:3856`); `CancelRaid` (`:3830`) and synced cancels or deletes do not, so it runs until group or session end or MAX_AGE (`Core/RaidInvite.lua:247-273`). Reproduced three ways; it invited a later login.
> - Low: series cancel (`s.x`) hides past weeks too; `DeleteRaid` scope series is that cancel (`:3850`).

## Raid sign-up

**`U[occId][key] = { st = A|T|B|X, rev, ... }` per character; effective status derived.**

> [!info]- Detail: transitions and issues
> - `GetSignupBlock` (`:2399`): blacklist, declined (`rj`), lock (request to join), level, `rm` (removed until a newer rev).
> - Organizer: `DeclineSignup :3989`, `ApproveRequest :4003`, `RemoveSignup :4016`, `RestoreSignup :4032`. Member: `SignUp :4090` (game), `SignUpFor :4052` (Discord, `Core/Bridge.lua:703`).
> - **Medium: member transition written twice, drifted.** Both redo checks (cancelled, over, status, block) and rev rules (beat `rm`, other characters). Locked raid: SignUpFor refuses, SignUp requests; over-long note: SignUp refuses, SignUpFor drops the old note (both reproduced).
> - Low: 6 h "raid is over" = `SIGNUP_CLOSE` (`Core/RaidPlan.lua:62`), but literal `6 * 3600` 13 times in `UI/RaidPlanUI.lua` (`:212, 234, 247, 282, 481, 534, 594, 661, 817, 1066, 1768, 2177, 2803`).
> - By design: removed is soft, declined sticky.

## Invite & sort run

**`active` in `Core/RaidInvite.lua`, saved to `db.raidInvite`, resumed after /reload (`:464`).** `inviting` or sorting; `waitCombat` in combat. Stops: Stop button, leaving the group, session end (grace), MAX_AGE, `DeleteRaid`.

## Reserves list

**`cur` with `o` (open), `cl` (closed at) in `Core/Reserves.lua`; host writes, others ask (RVR).**

> [!info]- Detail: transitions and issue
> - Open `:331`; close by hand or first pull (`:358`, `:760`); clear (`:370`, RVS x); LootReserve mirror (`:657`); dropped 10 s after leaving (`:748`).
> - Low: `OnList` (`:606`) accepts the authority or `cur.by`, so a former host stays a writer until the new authority (if it runs the addon) adopts the list (`MaybeAdopt :687-694`).

## Chess game

**`g.status` in `DisasterZone_Chess/Chess.lua`.**

```mermaid
stateDiagram-v2
    [*] --> invited: they asked me
    [*] --> asked: I asked
    invited --> active
    asked --> active: any move, ack or sync
    active --> over: Finish 232
```

> [!info]- Detail
> - `invited` / `asked` > `active` > `over` (`Finish :232`, guarded); any move, ack or sync promotes `asked` (recovers a lost accept).
> - Low: ladder results from either player (`CHL :734-739`), no game needed; `CHG` sync (`Merge :522-547`, check `:536`) lets the opponent end my game as "resign". Both reproduced; a fun ladder.

## Feedback item

**Status records (`k = "s"`), last-writer-wins by `rv` (`Core/Feedback.lua:1307-1335`); staff move any to any, `nil` reopens.** Low: a changelog mention forces `done` on read (`:986-992`), even over `removed`.

## Patch download slot and Boot

**No issues.** Slots `open` > `verifying` > `done`, back to `open` on a failed check (`Blame` / `ResetSlot`, `Core/Patch.lua:733-757`); async jobs check `dl ~= mine`. `Boot.state` set once per load.

## Re-verification 2026-11-12

**Every file:line re-read; five issues reproduced with `dev/tools/harness.py` (`dev/luaenv/bin/python`, `DISASTERZONE_ADDON_DIR=addon/DisasterZone`), scripts outside the repo.** Cards hold scenario, result, test to add.

> [!info]- Detail: reproduced, corrected, dropped
> - Reproduced: Invite & sort, HandOver, sign-up paths, demo toggle, both chess forgeries. Code reading only: award duplication, Reserves former host (cards name the confirming test).
> - Corrected: award duplication low (no live defect); cut-off duplication = `SIGNUP_CLOSE` vs `UI/RaidPlanUI.lua` (`Core/Events.lua:1054` is a separate guild-event rule); Reserves `:606`, not `:607`; chess `Merge` `:522-547`.
> - Dropped: "SignUp and SignUpFor find other characters differently": both use `GetMyCharacters()` = `{ me } + Linked(me)` (`Core/RaidPlan.lua:2750-2755`).

## Worth fixing

**All eight fixed 2026-11-12** (branch `fix/state-machines`; card `## Fix` = change, test, side-effect audit). Follow-ups: [[discord-requests-to-join-a-locked-raid]], [[chess-ladder-sync-trusts-any-result]]. Fix-ready cards in `04-Roadmap/Tasks/`:

| # | Severity | Fix | Where | Card |
|---|---|---|---|---|
| 1 | Medium | Invite & sort stops on raid cancel or delete (local or sync) | `Core/RaidPlan.lua:3830`, `Core/RaidInvite.lua:247` | [[invite-and-sort-follows-the-raid]] |
| 2 | Medium | HandOver keeps the role until its state went out | `Core/EventLive.lua:617-631` | [[event-handover-checks-the-send]] |
| 3 | Medium | One sign-up path, game and Discord | `Core/RaidPlan.lua:4052`, `:4090` | [[one-sign-up-path-for-game-and-discord]] |
| 4 | Low (was medium) | One award helper for roll sessions | `Core/Roll.lua:1948`, `:2210`, `:2764` | [[one-award-transition-for-roll-sessions]] |
| 5 | Low | Demo toggle cancels for everyone (`CancelSession` + RE) | `Core/Roll.lua:2807` | [[demo-toggle-cancels-rolls-for-everyone]] |
| 6 | Low | One constant for the raid-over cut-off (vs 13 literals) | `Core/RaidPlan.lua:62` | [[one-constant-for-the-raid-over-cut-off]] |
| 7 | Low | Reserves drop the former host | `Core/Reserves.lua:606` | [[reserves-drop-the-former-host-as-writer]] |
| 8 | Low | Chess results need both sides (no forged wins or "you resigned") | `DisasterZone_Chess/Chess.lua:734`, `:536` | [[chess-results-need-both-sides]] |
