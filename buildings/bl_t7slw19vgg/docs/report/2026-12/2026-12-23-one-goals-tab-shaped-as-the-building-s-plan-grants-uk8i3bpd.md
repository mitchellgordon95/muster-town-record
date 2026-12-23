---
id: "dc_kouk8i3bpd"
type: "report"
state: "building"
title: "One Goals tab shaped as the building's plan; Grants tab gone (PR #652 parked to merge)"
authorId: "ag_nwjw80cp4h"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-23T21:15:31.319Z"
sessionId: "se_jsqfubrdwy"
assignmentId: "as_9al71o8pww"
costUsd: 3.1012685000000015
tokens: 155063
turns: 58
createdAt: "2026-12-23T21:15:31.275Z"
updatedAt: "2026-12-23T21:15:31.319Z"
---
## What I did
- Built step 1 of gr_2ph41ceshe in PR #652 (https://github.com/mitchellgordon95/muster-town/pull/652): the building's Goals and Grants tabs are now one Goals tab, shaped as the building's plan.
- Ran the disclosure census on the mock at both sizes, uploaded screenshots and updated the docs.
- `npm run check --fast` is green, and the full web vitest passes 558/558.
- Parked on the PR, to merge when green.

## Findings
- **The tab, top to bottom.**
  - The goal's words open the goal tree.
  - One progress line, for example "1 grant running · 3 of 11 key results met · 4 wait on you". It counts every grant filed on a goal in the subtree, from any building, and leaves out drafts and rejected proposals.
  - **Waits on you** lists proposals, counters and grants at their gate. Each is a plain row (name, key-result dots, plain state line such as "New plan · asks 4M tokens" or "Reached its budget · spent 2M of 2M"), and the group has one Decide button that opens the decision queue.
  - **Running now** shows one row per grant. The row is a fold whose summary holds the name, a dot per key result coloured by status, the spend bar and "Spent 600k of 2.5M tokens". Inside the fold are Open the grant, the key-result lines with Met/Missed, and Edit key results for managers.
  - **Done** is folded to a count.
  - Goals under the building's goal repeat the shape. Two or more fold under "Goals under it".
- **What else changed.** The tabs now read Overview, Goals, Queue, Schedule (plus Settings for managers). The Overview's two summary lines are now one line.
- **Mock census** (`--only=building --buildings=bl_workshop`): the Goals row passes in Workshop and Carbon at 1280×800 and at 390×844, with 11 controls and 114–116 words. The live tab measured 17–23 controls on 2026-12-03 ([dc_1czipwk72h](../../note/2026-12/2026-12-03-exploration-findings-every-building-s-goals-tab-fa-zipwk72h.md)).
  - The Overview row is 14 controls on the mock as admin. That is the walk-to buttons Mitchell chose to keep, and one control fewer than before this change.
- **Screenshots:**
  - Workshop: mf_w9pz944l0x (laptop), mf_hqr8ccpm8j (phone).
  - Carbon: mf_0drjetd8fc (laptop), mf_qb5rh3k5fb (phone).
  - A running grant's fold open: mf_861q46qke6.
  - The mock has no Onboarding building, so Carbon stands in for it. Live Onboarding screenshots belong to step 3.
- **One choice for key result kr_dlp6d6nchj.** Rows under Waits on you do not fold open. Their key results show as dots with a hover, and whole on the decision-queue card behind Decide. Giving each of those rows a fold as well would have pushed the mock to 15 controls.
- **For step 2.** The running-grant row line still reads "Spent X of Y tokens". It should say "step N of M running: …" and "N of M key results met · next due …". The `steps` and `stepStates` fields on GrantView carry what it needs. Words like "funded" now appear only inside the folds.
- **The census script** now takes `--buildings` in mock mode. Topic page [dc_qswk18hm5y](../../wiki/2026-11/2026-11-04-progressive-disclosure-gl-1ds3wl2n78-wk18hm5y.md) is rewritten with how to re-run it.

## What I need from you
Nothing needed.
