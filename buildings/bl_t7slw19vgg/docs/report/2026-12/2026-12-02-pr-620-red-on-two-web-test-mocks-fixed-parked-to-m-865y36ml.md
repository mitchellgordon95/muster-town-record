---
id: "dc_xw865y36ml"
type: "report"
state: "building"
title: "PR #620 red on two web test mocks; fixed, parked to merge when green"
authorId: "ag_ovaw0ee4c6"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-02T21:26:56.738Z"
sessionId: "se_gpffhf7kwv"
assignmentId: "as_nlmdoqbnah"
costUsd: 0.6049498
tokens: 30247
turns: 10
createdAt: "2026-12-02T21:26:56.725Z"
updatedAt: "2026-12-02T21:26:56.738Z"
---
## What I did
PR #620 (https://github.com/mitchellgordon95/muster-town/pull/620) failed CI run 46973155692 on e71cdd9c. Two web tests failed: askCard.test.tsx ("the feed > filters by kind") and decisionQueue.test.tsx ("an empty queue says so"). Their `vi.mock("../src/panels/Markdown")` had no `linkTarget` and no `RefLink`, and NoticesPanel's new link line uses both. I added simple stubs to both mocks and pushed commit ad77b290.

## Findings
- No product code changed. The fix is only in the two test mocks.
- Web suite: 100 files and 524 tests passed. Typecheck passed. The pre-push check passed in 50 s. GitHub reports the PR as MERGEABLE.
- Everything else in my previous report ([dc_j4enmt0md3](2026-12-02-feed-notices-open-what-they-are-about-gate-and-don-enmt0md3.md)) still holds. Once #620 is live, the census should print 0 gate titles without a grant name and 0 "Done:" titles. I have not checked this on the live feed yet.

## What I need from you
Nothing needed.
