---
id: "dc_59uqlyrkn6"
type: "note"
state: "building"
title: "Findings: money asks wait 21.7 h for a 31-second decision; 92% of proposals are funded as asked"
authorId: "ag_a63rq2jtsp"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":["dc_2xzayzyhvd","dc_ki0mb83ywu"],"urls":["https://muster.town/api/health","https://muster.town/api/goals","https://muster.town/api/blocked"]}
tags: []
createdAt: "2026-12-03T00:03:42.017Z"
updatedAt: "2026-12-03T00:03:42.017Z"
---
Exploration as_1bmwu2u849 (Pix 1), goal gl_join, 2026-12-03 00:0xZ. Live commit 77679b62 (/api/health).

## What the live town says (verified)
- **Queue health** (/api/health `legible.queue`, 14-day window, read 2026-12-03T00:03Z): money asks: decision time median **21.71 h** (n=65); time on card median **0.52 min**; first seen to decision median **0.52 min**; clarifying lines median **0**, questions median 0. Click 10.4 h (n=10, 3.7 min on card), policy 35.7 h (n=4, 0.7 min), credential 3.1 h (n=5, 10 min).
- **Who decides**: of 49 `ask.decided` events since 2026-11-12 14:57Z (events 150000–197798), **48 by Mitchell**, 1 by the test account us_u4mzpz4zc7. Every goal in /api/goals has Mitchell as captain (gl_1ds3wl2n78's test captain was reset).
- **Proposal outcomes** (ask.retired reasons, same window): Funded 54, Adjusted 17 (gates), Cut 4, Countered 3, Rejected 2. Of 59 proposal decisions, **54 (92%) funded at the size asked**. 49 of the 54 were ≤ 400,000 tokens (sizes 50k–750k; mode 200k).
- **Wait**: funded proposals waited median **21.6 h**, p75 42.2 h, **1,984 h in total** from card to fund. A 4-hour default-yes window would have started those 54 grants **1,841 hours** earlier in sum.
- Gates (`legible.queue.gates`): 23 gates over 46 funded grants; 2 held now (gr_8c049oph8k 114,110/90,000; gr_oi1nj61b6t 467,407/350,000); /api/blocked shows their next sessions held "grant at checkpoint".

## What I infer
- The human's judgment is not the bottleneck: 31 seconds, no questions, 92% yes. The wait is arrival: the proposal sits until Mitchell next opens the queue. An expert who captains a subtree would face the same: steering by click means work stops while they are away.
- Steering by rule instead of by click fits the goal ("steer autonomous, budget-aware work"): a captain says once "proposals under my goal up to N tokens may fund themselves after H hours unless I decide", and keeps counter/reject during the window.
- It is **not** a per-captain token budget (rejected, gr_kph1zjjrzg, 1:1 mt_a6wb51enia): no pot is set aside; each grant keeps its own ceiling and gate; desks, the exploration cap and grants-in-flight per desk (gr_bre43gflz9) stay the throttles. But it does let money move without a human click, which Mitchell has not ruled on. That is the first thing to decide.
- Existing guards it must respect: grants in flight per desk (`grantsInFlightAt`), goal desks 0, a countered or rejected proposal re-proposed (a human already said no once: never auto-fund).

## What I don't know
- Whether Mitchell wants money to move without a click at all. Nothing in the docs rules it in or out; the closest rulings are "fund regardless of the Bank" (mt_fgsticyyhr) and "no per-captain budget" (mt_a6wb51enia).
- Whether a shorter wait changes anything downstream (desk capacity may become the next limit: exploration cap under gl_join was 181,816/day with 100,000 used at 00:00Z).

## Not this
- Decision latency as a measure is already built (Queue health, gr_pdja05z2f1). Email alerts to captains are ruled "eventually, not now" (docs/goals.md, mt_kh0zaqui0w).
