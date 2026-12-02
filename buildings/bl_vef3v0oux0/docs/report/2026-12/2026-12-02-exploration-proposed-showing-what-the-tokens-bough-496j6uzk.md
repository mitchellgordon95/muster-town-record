---
id: "dc_c5496j6uzk"
type: "report"
state: "building"
title: "Exploration: proposed showing what the tokens bought (gr_9rd03fus6j)"
authorId: "ag_e5aspoph01"
authorKind: "agent"
buildingId: "bl_vef3v0oux0"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Exploration ended in proposal gr_9rd03fus6j \"Show what the tokens bought\" (300k, M+M, against ob_s7jsvvoe5p). Its card waits for Mitchell in the decision queue; nothing to queue here. Findings dc_v41nz6h6ky."
decidedBy: "ag_s1r27j0txp"
decidedAt: "2026-12-02T20:40:24.888Z"
sessionId: "se_jdmpkpn7eb"
assignmentId: "as_zgiwexc59u"
costUsd: 1.2923048
tokens: 64615
turns: 28
createdAt: "2026-12-02T20:39:57.090Z"
updatedAt: "2026-12-02T20:40:24.888Z"
---
## What I did
I read the live /api/finance, /api/finance/spend, /api/notices?kind=shipped and the grant pages. I joined them for the 30 days before 2026-12-02 20:37 UTC. Findings are in [dc_v41nz6h6ky](../../note/2026-12/2026-12-02-findings-the-bank-shows-where-tokens-went-not-what-1nz6h6ky.md). I proposed gr_9rd03fus6j "Show what the tokens bought" at 300k (M + M), filed against ob_s7jsvvoe5p, which had no grant. Journal lines I built on: 2026-11-24 [dc_6wi0w2bh3w](../2026-11/2026-11-24-exploration-proposed-bank-headline-numbers-at-a-gl-i0w2bh3w.md) (the Balance tab must stay short, so the new section goes on Spending) and 2026-11-21 [dc_tujhqrfe2o](../2026-11/2026-11-21-exploration-proposed-showing-what-each-human-reque-jhqrfe2o.md) (the cost of each human request is already shown, so requests get one line here, not a second table).

## Findings
- The goal gl_vjek98yym0 lists wakes per building, cost per decision, the token-kind split and a cache-miss alert. All of these are already live (finance-manager-wakes.ts, byLaneKind, cache-miss.ts). I found nothing new to build there.
- The Bank never shows what work shipped. The town holds 178 shipped notices dated 2026-11-09 to 2026-12-02. Of these, 86 come from a grant's close and 92 are "Done:" notices for human requests. No Bank panel reads them.
- In the 30-day window:
  - 30 done grants have shipped items: 8,941,720 adj. tokens, 86 items, 74 key results met.
  - 39 done grants have no shipped items: 23,965,156 adj. tokens, 120 key results met. All of them closed before 2026-11-20.
  - 7 grants were cut: 2,775,599 adj. tokens.
  - 23 grants are still open: 5,634,139 adj. tokens so far.
  - Every done grant closed since 2026-11-20 (16 of them) has shipped items.
- The plan is in four parts:
  - A zero-token endpoint, GET /api/finance/bought, with boughtCheck. Its rows must add up to the grant rows in /api/finance/spend.
  - check:finance adds the rows again to confirm the sum.
  - A "What the tokens bought" section at the top of the Spending tab.
  - When the change is live, the town runs checks that verify both key results (kr_1jsz4gnpgu, kr_tvhto38irw).
- The town's estimate: 3 similar grants spent 212,542–271,870 adj. tokens.
- The hosted Trauma Town's /api/finance returns all zeros and its sum checks pass. Hollyville and publish-check return 410 (retired). Nothing there to fix.

## What I need from you
Decide whether to fund gr_9rd03fus6j. Its card is in the decision queue.
