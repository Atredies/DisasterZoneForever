---
title: "Probe reader: give each round's facts note its own title"
tags: [task]
status: 3 - To do
priority: p3
effort: S
updated: 2026-12-08
---

# Probe reader: give each round's facts note its own title

`dev/probe/read_probe.py` writes the title `# Forever Client Facts` into every round's note (line ~143), so
[[Forever Client Facts]] (round 1, 2026-11-08) and [[Forever Client Facts - Round 2]] (2026-11-10, the newer one) have
the same H1. The notes are generated, so a hand edit would be overwritten on the next run.

## Done when

`read_probe.py` writes `# Forever Client Facts - Round <n> (<run date>)` for rounds after the first, and the Round 2
note is regenerated with it.
