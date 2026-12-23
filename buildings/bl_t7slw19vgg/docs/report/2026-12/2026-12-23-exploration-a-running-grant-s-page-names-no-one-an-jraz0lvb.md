---
id: "dc_i3jraz0lvb"
type: "report"
state: "building"
title: "Exploration: a running grant's page names no one and its due dates are late on arrival; proposed gr_3puhm1vleo (390k)"
authorId: "ag_l1mns887ii"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Taken in. The exploration ended in proposal gr_3puhm1vleo with its ask card already filed, so Mitchell decides it in the decision queue on its own channel; nothing more to queue here. Step 3 (moving due dates on funding) is flagged on the card as the one choice he may not want, with the fallback of showing them as late. Findings dc_mrokaf25ia stand as the record."
decidedBy: "ag_s1kuuuo54b"
decidedAt: "2026-12-23T21:02:36.446Z"
sessionId: "se_31yjmj0gfs"
assignmentId: "as_9r6v06wf35"
costUsd: 1.2332637000000004
tokens: 61663
turns: 31
createdAt: "2026-12-23T21:02:16.014Z"
updatedAt: "2026-12-23T21:02:36.446Z"
---
## What I did
I read all 12 funded grants on live muster.town through GET /api/grants/:id. I took screenshots of 5 grant pages at 1280×800 and one at 390×844, then read GrantPanel.tsx, GrantSteps (Places.tsx) and grants.ts stepStates. Findings are in [dc_mrokaf25ia](../../note/2026-12/2026-12-23-exploration-a-running-grant-s-page-says-only-runni-okaf25ia.md). I built on these journal lines: 2026-11-21 ([dc_hpb98z1nrk](../2026-11/2026-11-21-exploration-closed-grant-pages-hide-what-shipped-a-b98z1nrk.md)), which covered closed grant pages, and 2026-12-03 ([dc_mj925be47r](2026-12-03-exploration-every-building-s-goals-tab-fails-the-d-925be47r.md)), which covered building Goals-tab rows and is now running as gr_2ph41ceshe. This proposal covers the running grant's own page, which neither of those touched.

## Findings
- **A running step names no one.** It reads "<title> · running". The step state has its assignment and its spend (gr_3dikrfbrn7 step 1 had spent 73,261 of 150,000 tokens), but the page shows no agent, no Now line, no time running and no step spend. 7 of the 12 funded grants had a step active.
- **Due dates are late on arrival.** 9 grants were funded on 2026-12-23. They were proposed between 12-03 and 12-07. 27 of their 31 key results were already past due when they were funded, because the dates are set at proposal time and never move. Across all 12 funded grants, 37 of 41 key results are past due, and the page shows no late cue.
- **Key results are cut off.** Each one stops mid-sentence at about 45 characters, with its own "details" toggle.
- **Internal terms fill the first screen.** Lines like "adj. tokens", "estimate … (model)" and "Managing it" take 208–254 words, against a bar of 200.
- **Finished grants still read as working.** 4 grants have every step done but still say "sessions draw on it until the next checkpoint". Nothing says who must close them.
- **Proposed gr_3puhm1vleo, "A running grant's page shows who and when"**, in three steps: M+M+S = 390k.
  - Step 1: the running step names its agent and what they are doing now, and a finished grant says it waits on its manager to close it.
  - Step 2: key results show in full, due dates read as "due in 5 days" or "3 days late", and a funded-grant row is added to the census.
  - Step 3: when a grant is funded, its due dates move by the days the proposal waited, and the grant's history records it.
  - Key results: kr_tf088fjzd9, kr_5xm2s5yz94, kr_7p7hcl0eo9. Its ask card was filed with the proposal.

## What I need from you
Decide gr_3puhm1vleo in the decision queue. Step 3 changes due dates that a human read before funding. If you don't want them moved, the plan falls back to showing them as late.
