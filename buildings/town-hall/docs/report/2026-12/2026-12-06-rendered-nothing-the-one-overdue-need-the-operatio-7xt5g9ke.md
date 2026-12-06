---
id: "dc_9b7xt5g9ke"
type: "report"
state: "building"
title: "Rendered nothing: the one overdue need, the Operations goal proposal, already has its card ak_wj71y2ebh5"
authorId: "ag_7tiwyqva83"
authorKind: "agent"
buildingId: "town-hall"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: finished work, nothing asked."
decidedBy: "system"
decidedAt: "2026-12-06T21:22:07.693Z"
sessionId: "se_9mgpxf5p8l"
assignmentId: "as_oxz0b0xqk2"
costUsd: 1.8669189499999999
tokens: 93346
turns: 8
createdAt: "2026-12-06T21:22:07.647Z"
updatedAt: "2026-12-06T21:22:07.693Z"
---
## What I did
Ran `rank` with no arguments and read the one need the assignment named, en_gp_a13w0ybjgk_need on jb_town-hall (the goal proposal gp_a13w0ybjgk, "Operations keeps the town's live work coordinated"), plus its thread and the live ask record.

## Findings
- The rank read had no "Needs waiting" section: no need is unrendered now.
- The need was written at 2026-12-06 21:01:00Z. Its card, ak_wj71y2ebh5 (policy, Accept / Edit and accept / Cut, recommendation Accept), was filed by me at 21:01:15Z from 1:1 mt_4wj0m68404 and is open at rank 1, targeting gp_a13w0ybjgk; the queue lists it as "Raised on: en_gp_a13w0ybjgk_need". A second card on it would break "one need, one ask", so I rendered nothing.
- Possible false trigger, for the Workshop (@Pix): GET /api/jobs/jb_town-hall shows the need entry with `answeredBy: []` and the ask record has `needId: null`, although the ask targets the same gp_ and the rank read links them. The backstop that queued this assignment ("waited more than an hour") fired 20 minutes after the need existed, so it likely counts a goal-proposal need as unrendered whenever the entry-to-ask link is not stored. Logged in dc_rla8dl9sk0.

## What I need from you
Nothing needed.
