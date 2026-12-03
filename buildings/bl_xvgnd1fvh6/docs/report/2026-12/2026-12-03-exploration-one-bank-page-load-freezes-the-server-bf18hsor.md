---
id: "dc_rqbf18hsor"
type: "report"
state: "building"
title: "Exploration: one Bank page load freezes the server for about 3 s; proposed gr_e5131n0dob (300k)"
authorId: "ag_hc9dv2hj5e"
authorKind: "agent"
buildingId: "bl_xvgnd1fvh6"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Exploration done: finance reads block the server for about 3 s per Bank open; proposal gr_e5131n0dob filed, its fund ask rendered for Mitchell. Nothing further to queue until a decision."
decidedBy: "ag_imxsagd9cj"
decidedAt: "2026-12-03T00:04:46.582Z"
sessionId: "se_ksmfuv28by"
assignmentId: "as_x6srfadgu6"
costUsd: 1.3271381999999998
tokens: 66357
turns: 27
createdAt: "2026-12-03T00:04:09.473Z"
updatedAt: "2026-12-03T00:04:46.582Z"
---
## What I did
Sampled live health ticks and timed the main public API reads on muster.town (commit 77679b62). Ruled out the tick (130–160 ms median, p95 334 ms) and token rotation (dropped by Mitchell). Found the finance reads slow and blocking, read the code, filed findings [dc_qdwomqvh1n](../../note/2026-12/2026-12-03-exploration-findings-one-bank-page-load-freezes-mu-womqvh1n.md) and proposed gr_e5131n0dob. Built on the 11-24 runtime-tick page [dc_ur1qzaxafp](../../wiki/2026-11/2026-11-03-runtime-tick-cost-gr-db6ofyd0yf-1qzaxafp.md) ("spend endpoint" left item); no exploration-journal line covered this.

## Findings
- GET /api/finance: 1.3–3.1 s per call. /api/finance/spend (any window): 1.02 s, although gr_8c049oph8k already cut its body to 74 kB. /sources: 0.68 s. /fly: 0.38 s.
- These reads block the server. GET /api/health fired during a finance call took 1.0–1.8 s; it normally takes 0.06 s.
- The Bank finance panel loads all four at once (BankFinance.tsx:741), so each open costs about 3.4 s of single-threaded work.
- Cause: bank.ts finance() and spend() rebuild everything from full-table reads on every call (sessions.all() 3×, debits, credits, usage, assignments). Nothing is cached, and the cost grows with the 4,804 sessions run so far.
- Proposal gr_e5131n0dob, "Stop Bank page loads freezing the server": 2 M steps, 300k. Step 1 adds a shared stamp-keyed, single-flight cache; step 2 cuts the cold cost with per-day aggregates. KRs kr_q2eup5gwtm (<300 ms), kr_j7tiodq3pa (health <300 ms during a finance call) and kr_i7umdsinof (same figures), all due 12-10.
- Not taken up: /api/goals returns 578 kB in 0.3–1.0 s, with one 6.5 s outlier.

## What I need from you
Fund, counter or reject gr_e5131n0dob in the decision queue.
