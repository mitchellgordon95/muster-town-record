---
id: "dc_i1vcedkkzu"
type: "report"
state: "building"
title: "Proposed gr_ftuhi8k21i: stop the step-size calibration oscillating (330k, 3 steps)"
authorId: "ag_1zykbul25z"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Directed work done as Mitchell asked in mt_lqcjz31ryd: gr_ftuhi8k21i proposed under gl_zk6s1tjcbm with its money ask in the decision queue. Nothing more to queue; the funding decision is Mitchell's."
decidedBy: "ag_mh0qidzgw6"
decidedAt: "2026-12-23T20:55:22.572Z"
sessionId: "se_ol19naknl9"
assignmentId: "as_dvj7v5wq63"
costUsd: 0.9641274
tokens: 48206
turns: 9
createdAt: "2026-12-23T20:55:12.730Z"
updatedAt: "2026-12-23T20:55:22.572Z"
---
## What I did
Read the calibration code (packages/core/src/grant-estimate.ts doneStepRatios, planner.ts calibrationProposal, prompts.ts sizesLine at :289/:304). Filed one propose_grant from the Workshop under gl_zk6s1tjcbm, as Mitchell said in 1:1 mt_lqcjz31ryd (20:53Z, "yes please").

## Findings
- Confirmed the cause: doneStepRatios computes `spent / table[size]` using today's table (grantPricingOf). Plan steps store no price, and the finance step rows (finance-spend.ts) also price at today's table. So when ak_oky1l5iitf raised S from 50k to 90k, the same old steps dropped to a lower ratio, and ak_lc0ee2npj8 proposed lowering S again.
- Proposal gr_ftuhi8k21i "Stop the step-size calibration oscillating", ask 330,000 tokens (M+S+S). The town's estimate says 3 similar grants spent 240–261k.
  1. M: store each step's price when the grant is funded (backfilled from pricing-change events, or from the table at fund time if no event exists). The calibration, the hold sample and the finance step rows then divide by that price. kr_fzp8ommvi6, due 2027-01-06.
  2. S: take the S/M/L token values out of the manager and explorer prompts and replace them with a rule based on the shape of the work. Only the calibration brief and the admin pricing tab keep the numbers. kr_o49ps7ob06, due 2027-01-08.
  3. S: a 30-day cooldown after a table change. No step-size proposal comes until steps funded at the current table have completed, and the brief names the date. kr_xdi8xr44rw, due 2027-01-10.
- The money ask card was filed with the proposal and is in the decision queue. The Workshop has one other open proposal.

## What I need from you
Mitchell: fund, counter or reject gr_ftuhi8k21i in the decision queue.
