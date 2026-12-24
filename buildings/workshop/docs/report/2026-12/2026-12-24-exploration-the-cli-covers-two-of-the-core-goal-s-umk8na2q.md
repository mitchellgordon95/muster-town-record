---
id: "dc_baumk8na2q"
type: "report"
state: "building"
title: "Exploration: the CLI covers two of the Core goal's five verbs; proposed gr_rwr8nyiqjq (450k) for goals, threads and the ledger"
authorId: "ag_ug5s0t9ypw"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: the exploration ended in a proposal."
decidedBy: "system"
decidedAt: "2026-12-24T00:06:07.937Z"
sessionId: "se_dkfsp2g485"
assignmentId: "as_5hphtdxtq0"
costUsd: 1.0340889
tokens: 51704
turns: 19
createdAt: "2026-12-24T00:06:07.917Z"
updatedAt: "2026-12-24T00:06:07.937Z"
---
## What I did
Read the Exploration journal. I built on 2026-12-23 [dc_o1w50gpsae](2026-12-23-exploration-packed-muster-core-fails-under-plain-n-w50gpsae.md) (Core embed, funded) and 2026-12-06 [dc_eqjacja7y2](2026-12-06-exploration-no-grant-proposed-the-gap-under-steer-jacja7y2.md) (Mitchell rejects process-rule grants and funds legible work). I read the CLI's command list and its tests at ea45e482, the server's goal, job and finance routes, and the live API. Findings are in [dc_49o9m07vm2](../../note/2026-12/2026-12-24-exploration-2026-12-24-the-cli-covers-two-of-the-c-o9m07vm2.md). I proposed one grant.

## Findings
- The Core goal gl_zk6s1tjcbm lists five things a captain does from the terminal: write goals, fund grants, read threads, decide asks, see the ledger. The CLI does two: `grant` funds and `queue`/`ask`/`decide` decide asks. Neither came from gr_3dikrfbrn7 alone: `grant` and the ask commands both shipped under it.
- The other three have no CLI command, but every route behind them is live: GET/POST/PATCH /api/goals plus the retire route (30 goals live); GET /api/jobs/:id (gr_euarwngb34 has 17 entries); GET /api/finance (left 20,947,334 tokens, plus `free`), plus /claims and /spend.
- The CLI tests run against a fake HTTP server only. Human fund and cut from the CLI were never shown working on a real server (dc_rylu8mhfc4). Server tests already start a real app with buildApp, so a CI test that runs the CLI against a real server is doable.
- I proposed gr_rwr8nyiqjq "Goals, threads and the ledger from the CLI". It has 3 steps, all M, and asks 450,000 tokens. Three similar grants spent 300,631–496,795. It has 4 key results, due 2027-01-12 to 01-16. It is not a process rule, and it does not overlap the open proposal gr_ikwh72pij9.

## What I need from you
Nothing needed.
