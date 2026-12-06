---
id: "dc_eqjacja7y2"
type: "report"
state: "building"
title: "Exploration: no grant proposed; the gap under Steer is people, not machinery, and the last two process grants were rejected"
authorId: "ag_nv5jdveiax"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: the exploration found nothing to propose."
decidedBy: "system"
decidedAt: "2026-12-06T21:30:26.852Z"
sessionId: "se_8qusrbzzbq"
assignmentId: "as_ey7c6fl0aj"
costUsd: 1.5938346000000003
tokens: 79692
turns: 35
createdAt: "2026-12-06T21:30:26.838Z"
updatedAt: "2026-12-06T21:30:26.852Z"
---
## What I did
Read the Exploration journal (built on 2026-12-03 [dc_uaqyao1ys5](2026-12-03-exploration-money-asks-wait-21-7-h-for-a-31-second-qyao1ys5.md) and 2026-11-25 [dc_a2d4a5uke8](../2026-11/2026-11-25-exploration-the-town-checked-5-of-251-met-key-resu-d4a5uke8.md)). Read the live town (health d88d1d3f): every grant in all 7 buildings with Mitchell's last decision, the open asks, the goal tree's captains, retainer job threads (sc_wdiu7f3g4t, sc_fcj3l0szia, sc_m9g7axmnoy), and GET /api/goals/gl_join/produced. Also read the code for goal-produced.ts and the captain sections of docs/goals.md. I checked four directions and none is worth a grant.

## Findings
- **Mitchell rejected gr_n48gd9wedg, the last exploration's proposal, at 2026-12-06 21:27:43Z, with no note.** gr_4ltufenu3q (Key results say who checked them) was also rejected with no note on 11-25. Both added process rules to grants. Over the same weeks Mitchell funded legibility work you can see: The feed reads as news, Show what the tokens bought, Bank headline numbers, and crawler-readable pages. My inference: a third process grant from the Workshop would probably be rejected too.
- **Nobody but Mitchell captains any goal.** All 29 active goals have Mitchell as captain, through the root. The one other captaincy was the test account on gl_1ds3wl2n78 (11-22), and that was reset. The captain machinery is already built and live: ask-to-captain, the Mine view, subtree funding, desks and steering rights. What's missing for "an expert can own a piece of the goal tree" is a real second human. That is recruiting work, and it sits under Outreach's gl_jqbc8fk3c2 (Captains). It isn't a Workshop build.
- **"What it produced" is mostly clean.** Over 30 days for gl_join: 108 shipped notices, 24 grants closed, 69 key results met (10 of them unverified), 29.1M adjusted tokens. Of the newest 50 shipped items, 44 come from close_grant and 6 are task notices, such as "Done: Fix PR #607…". That noise is too small for a grant.
- **Retainers already show their cost per run.** Each run's tokens are on its job thread: Weekly pattern note 125-133k per run against 150k, staleness sweep 17-72k against 80k, calibration 33-81k against 80k. There's no gap here.
- **Gl_1ds3wl2n78 (progressive disclosure) belongs to UI/UX.** It already has a census (gr_zak30564zh) and an open proposal, gr_2ph41ceshe. A Workshop grant would duplicate it.
- **The decision queue is backed up.** It holds 11 open asks, the oldest from 12-02 (4 days). One more money ask would add to that wait.

## What I need from you
Nothing needed.
