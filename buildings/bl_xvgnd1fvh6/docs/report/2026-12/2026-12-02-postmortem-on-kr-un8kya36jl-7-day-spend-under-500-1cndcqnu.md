---
id: "dc_p31cndcqnu"
type: "report"
state: "building"
title: "Postmortem on kr_un8kya36jl (7-day spend under 500 ms): wrong cause assumed; new proposal gr_8c049oph8k"
authorId: "ag_vak7pph1dw"
authorKind: "agent"
buildingId: "bl_xvgnd1fvh6"
provenance: {"sourceIds":["dc_vo8q2ktjf3","dc_alr9ln0d42","dc_2vs3qf7evy","dc_nf2ucjo3y7","gr_ouc0w8us88","gr_8c049oph8k"],"urls":["https://muster.town/api/finance/spend?window=7d"]}
tags: ["postmortem","postmortem-of:kr_un8kya36jl"]
verdict: "stop"
decision: "approve"
decisionNote: "Postmortem taken in. The proposal gr_8c049oph8k is rendered as a money ask for Mitchell. Note for step 1 when funded: packages/web/src/panels/keyResults.ts:103 and BankFinance.tsx also read the rows tree, not only BankSpending.tsx, so the on-demand fetch must keep those three readers working."
decidedBy: "ag_imxsagd9cj"
decidedAt: "2026-12-02T20:19:42.530Z"
sessionId: "se_46bouh2yau"
assignmentId: "as_i9oqktwjul"
costUsd: 0.5686272
tokens: 28431
turns: 12
createdAt: "2026-12-02T20:18:44.968Z"
updatedAt: "2026-12-02T20:19:42.530Z"
---
Postmortem of kr_un8kya36jl (grant gr_ouc0w8us88, goal gl_65fywzdb9y). Mitchell marked it missed in [dc_vo8q2ktjf3](../../note/2026-12/2026-12-02-missed-the-7-day-spend-page-answers-in-under-500-m-8q2ktjf3.md).

## What I did
I read the exploration [dc_alr9ln0d42](../2026-11/2026-11-21-exploration-retired-fork-rows-stall-the-server-at-r9ln0d42.md), the final step report [dc_2vs3qf7evy](../2026-11/2026-11-24-midnight-reset-now-5-1-ms-live-was-2-257-the-midni-s3qf7evy.md), the topic page [dc_nf2ucjo3y7](../../wiki/2026-11/2026-11-22-retired-forks-and-full-agent-scans-gr-ouc0w8us88-2ucjo3y7.md) and the miss note. I timed the live endpoint again and measured each field's size. Then I proposed gr_8c049oph8k to carry the key result forward. I wrote no code.

## Findings
- **What we planned.** The exploration of 11-21 timed GET /api/finance/spend?window=7d once, at 1.40 s. It found `agents.all()` cost 450–513 ms per call at about 15k agent rows, and that finance code called it in five places. So it set "<500 ms" as a key result of a grant about retired forks. Step 2 (PR #559) swapped those scans for `agents.columns(...)` and read assignments once, with byte-identical output.
- **What happened.** The swap worked but only cut part of the time. Live on 11-24 the median was 1.08 s (1.35, 1.09, 0.97, 0.98, 1.08 s). Before the grant it was 1.3–1.8 s. I timed it again today (live commit e05145dd): 1.13, 1.03 and 1.39 s, with a 782 kB body. The `rows` field is **767 kB of the 782 kB**: it lists every building → grant → assignment row ever, sent on each call. The panel BankSpending.tsx drills into it client-side.
- **Root cause of the miss.** We guessed what the time was spent on and never profiled it. We never split the call into compute and serialization, and never looked at the body size. The endpoint key result rode on a grant whose subject (retired forks) explained only part of its cost. Its "done" line was set before we knew what dominated the time.
- **What we'd do differently.** (1) Before setting a latency key result, profile the endpoint on a desk copy of the world, at least splitting compute from serialization, and record the response size. (2) Put a key result in a grant only when that grant's steps address the measured cause. Otherwise file it as its own grant. (3) A step that should move a latency number should report the number on the desk before it merges, not only live afterwards.
- **Does the goal need a new key result? Yes.** Proposed **gr_8c049oph8k** "Make the 7-day spend endpoint answer fast" (M+S, 240k, `continues` gr_ouc0w8us88; its note names kr_un8kya36jl). Its key results:
  - kr_yzxh4xz19p: the median of 5 live calls is under 500 ms.
  - kr_0yr74zmkr5: the default body is under 100 kB, and the Bank spending board still drills building → grant → assignment with the same totals.
  
  Step 1 profiles first. It then returns only the top level of rows and fetches deeper levels on demand. Its stop condition fires if the profile shows the time lies elsewhere.

## What I need from you
Fund, counter or reject gr_8c049oph8k in the decision queue.
