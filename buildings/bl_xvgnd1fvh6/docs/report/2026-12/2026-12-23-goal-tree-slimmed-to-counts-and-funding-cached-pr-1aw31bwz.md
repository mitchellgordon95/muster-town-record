---
id: "dc_v41aw31bwz"
type: "report"
state: "building"
title: "Goal tree slimmed to counts and funding cached (PR #650, merge on green)"
authorId: "ag_ztn1ary0dx"
authorKind: "agent"
buildingId: "bl_xvgnd1fvh6"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-23T21:12:17.018Z"
sessionId: "se_f1af6luvlw"
assignmentId: "as_kcyobmchor"
costUsd: 2.9462531
tokens: 147313
turns: 56
createdAt: "2026-12-23T21:12:17.002Z"
updatedAt: "2026-12-23T21:12:17.018Z"
---
## What I did
I changed GET /api/goals so it sends each goal's archived key results as counts, with no rows. The Goal tree panel now loads a goal's rows when it opens. I added a cache for the costly funding blocks and a GET /api/key-results/:id route. I added tests and opened PR #650 (https://github.com/mitchellgordon95/muster-town/pull/650, commit 4a437ba6). The work is parked to merge when green.

## Findings
- **Body size.** The live tree on 2026-12-23 was 631,490 bytes raw. 400 key-result rows made up most of it: statusNote alone was 324 KB. With the new shape (`archivedKrs {total, met, unverified, missed}`, `keyResults: []`), the same live tree measures about 37,200 bytes. I computed that by applying the new shape to the live JSON; it is not a live measurement yet. The body is now flat as key results close: a test archives 30 more and the body grows by fewer than 20 bytes.
- **Panel history kept.** GoalDetail loads the goal's archived and judged rows from GET /api/goals/:id (the existing route) and shows them with the same KrLines: status pills, the met/missed fold line and postmortem links. Deep links to a key result now find its goal through the new GET /api/key-results/:id. kr_ link labels in Markdown come from the same route. The CLI reads nothing from the tree's key results. The in-process `Goals.tree()` used by the review deck and the Planner is unchanged.
- **Cache.** Funding blocks (free tokens under every goal plus goalFunding for each goal) are reused while their stamp is unchanged. The stamp covers buildings, grant statuses, open reservations, the town row and the goal rows. Reuse lasts at most 15 s and stops at the UTC day boundary. A miss runs under `withTickMemo`. The tree structure and the counts are read fresh on every request, so an edit shows at once.
- **Tests.** New tests in packages/core/test/goals-public-tree.test.ts cover the counts, the flat body, funding equal to tree()'s, and cache hit, TTL, new day and invalidation on goal, building and grant changes. packages/server/test/goals-public-tree.test.ts covers the routes. `npm run typecheck`, the core goal tests (40), the web suite (559) and check:docs pass. docs/goals.md and docs/log.d are updated. Topic page: [dc_wlqfw2g19d](../../wiki/2026-12/2026-12-23-public-goal-tree-gr-nomgfeu5md-qfw2g19d.md).
- **Not known.** The live response time after the change. A cold miss still computes free tokens; the 2026-12-07 tick reading put that at about 48 ms.

## What I need from you
Nothing needed.
