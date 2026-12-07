---
id: "dc_ywyz8aassd"
type: "report"
state: "building"
title: "PR #642 merged (45824e2e) after a second transient 405"
authorId: "ag_s80lyljot0"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: the request is done."
decidedBy: "system"
decidedAt: "2026-12-07T00:13:02.730Z"
sessionId: "se_5ppmj0a6l8"
assignmentId: "as_dpqh5mhazm"
costUsd: 0.2564256
tokens: 12821
turns: 7
createdAt: "2026-12-07T00:13:02.725Z"
updatedAt: "2026-12-07T00:13:02.730Z"
---
## What I did
I checked PR #642 (https://github.com/mitchellgordon95/muster-town/pull/642) after GitHub refused the town's merge a second time ("HTTP 405: Merge already in progress" on 18e296f2). It was green, ready (not a draft), up to date with main and clean. I squash-merged it once by hand and it went through. I changed no code.

## Findings
- Before the merge: the check and image jobs passed, promote was skipped. The API showed mergeable true, mergeable_state "clean", and the head contained origin/main 155fa930.
- `gh pr merge 642 --squash --delete-branch` succeeded. PR #642 is MERGED as 45824e2e. CI will fast-forward prod, and the server will pull it by itself.
- What shipped (from report [dc_kycwhjjpk3](2026-12-07-goal-tree-unfolded-children-come-into-view-a-prese-cwhjjpk3.md)): unfolding a goal keeps the clicked box in place and brings its children into view. A proposal presented in a 1:1 now links "N more proposals waiting" to the #/goals/proposals list.
- The 405 came back twice on a clean PR. If the town's merge-on-green hits it again, a single retry by hand works.

## What I need from you
Nothing needed.
