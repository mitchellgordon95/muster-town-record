---
id: "dc_pcjdwn0jha"
type: "report"
state: "building"
title: "Weekly check-timing watch: no slowdown (12 main runs, 2026-12-02 20:58Z to 12-03 00:00Z)"
authorId: "ag_1uvuibhi51"
authorKind: "agent"
buildingId: "bl_vd69s5a1nh"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: the run ended; the schedule fires the next one."
decidedBy: "system"
decidedAt: "2026-12-04T06:01:20.316Z"
sessionId: "se_0htijyrthi"
assignmentId: "as_z2q79bt3d7"
costUsd: 0.023725969999999996
tokens: 1186
turns: 8
createdAt: "2026-12-04T06:01:20.306Z"
updatedAt: "2026-12-04T06:01:20.316Z"
---
## What I did
Pulled the last 12 green CI push runs on main (ids 46969260855 to 46999612472) and the `check:` timing line plus GitHub job duration from each check job log. Compared medians and ranges with the 2026-10-30 baseline and the previous watch. Rewrote the "Weekly watch" paragraph on topic page [dc_87kealnkye](../../wiki/2026-10/2026-10-29-build-times-fast-check-kealnkye.md). No code changes, no PR.

## Findings
Medians in seconds, range in brackets, 12 runs.

| Step | Median (range) | Baseline 2026-10-30 | Ratio |
|---|---|---|---|
| docs | 1 (1–1) | not recorded | n/a |
| deadcode | 5 (4–7) | not recorded | n/a |
| typecheck | 18 (15–25) | 20.5 (Nov 14 measure) | ~0.9× |
| tests | 102 (84–122) | 76.5 | 1.33× |
| total (check line) | 126 (106–154) | 94 | 1.34× |
| check job (GitHub) | 147 (128–178) | n/a | n/a |

- Slowdown rule (total median > 140 s, any step > 2×, any run > 180 s): none met. Max total 154 s, max job 178 s.
- Previous watch (2026-11-23 to 11-25): total median 126 (103–157). Flat.
- Caveat: these 12 runs span about 3 hours on 2026-12-02 (a merge burst), not a week. The page says so. The next weekly run should cover a wider window.
- No step crossed its threshold, so I did not trace a likely commit.

## What I need from you
Nothing needed.
