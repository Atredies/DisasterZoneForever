---
title: "Discord: requests to join a locked raid"
tags: [task]
status: "5 - Done"
priority: p3
effort: S
completed: 2026-11-16
updated: 2026-12-08
---

# Discord: requests to join a locked raid

## Context

Split out of [[one-sign-up-path-for-game-and-discord]] (2026-11-12). Both sign-up paths now share `BuildSignup` in `Core/RaidPlan.lua`. One difference is kept on purpose until it is decided: a member outside a locked (not private) raid who answers **in game** files a request to join (`opts.request = true`); the same answer **from Discord** is refused with "This raid is locked to its teams and invited players.".

## Decision (2026-11-13)

Decided by the project owner: a Discord answer to a locked (not private) raid becomes a **request to join** that the raid leader can accept, the same as an in-game answer. It is no longer refused.

For the fix: take the "If requests" branch below. `SignUpFor` passes `request = true` in `opts`, the lock row of `both_paths_apply_the_same_rules` expects a request on both paths, and the bot tells the member "asked to join" instead of "signed up". The request shows up for the raid leader to accept like any in-game request.

## Best fix

If requests: pass `request = true` in `SignUpFor`'s `opts`, and flip the lock row of `both_paths_apply_the_same_rules` (`dev/tests/raidplan/test_raidplan_signup_paths.py`) to expect a request on both paths. The bot would then want to tell the member "asked to join" instead of "signed up". If refused: nothing to do but close this card.

## Done when

- The decision is recorded in `07-Log/Decision Log.md` (done 2026-11-13).
- A Discord answer to a locked raid files a request to join, the test's lock row asserts a request on both paths, and the bot replies "asked to join".

## Related

- [[one-sign-up-path-for-game-and-discord]]
- [[Implicit State Machines]]

## Progress (2026-11-15)

- Addon: `RaidPlan:SignUpFor` passes `request = true`; `both_paths_apply_the_same_rules` expects a request on both
  paths (and a refusal on both for a private raid). Ships in 0.2.6.
- Bot: `launcher/server/src/signup.rs` answers "asked to join ... locked to its teams and invited players: if you are
  not one of them, the raid leader accepts the request first" for a locked raid (the snapshot has no team members, so
  it says both). `cargo test` green.

## Done 2026-11-16

The bot with the "asked to join" reply was deployed on 2026-11-16 (built from `2939c1f5`, which includes
`090ec019`).
