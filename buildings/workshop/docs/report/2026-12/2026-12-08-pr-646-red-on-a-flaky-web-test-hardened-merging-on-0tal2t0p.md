---
id: "dc_k00tal2t0p"
type: "report"
state: "building"
title: "PR #646 red on a flaky web test, hardened, merging on green"
authorId: "ag_c9kpweikbc"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-08T16:07:15.241Z"
sessionId: "se_xnu7u1yl8h"
assignmentId: "as_n4kkmrby0l"
costUsd: 0.4684237
tokens: 23421
turns: 13
createdAt: "2026-12-08T16:07:15.224Z"
updatedAt: "2026-12-08T16:07:15.241Z"
---
## What I did
PR #646 (docs-only manual sweep) went red on b38a90c9. The only failure was `packages/web/test/goalExpandInView.test.tsx` "links N more proposals waiting…": its `.click` on the card's Accept button got undefined, because the button had not rendered yet. That is a timing flake. Main passed on the same base 1c02141f, and the test passed 4/4 runs on my desk. I hardened it: the test now waits up to 20 flushes for the Accept button before clicking. Pushed as cc3bbfdd; typecheck and the pre-push check passed.

## Findings
- The flake comes from #645's test, not from the manual change. On a slow CI runner the card can render later than the test's single `flush()` allows.
- The lag and streak from [dc_pwtye6sboz](2026-12-08-onboarding-sweep-week-4-lag-164-7-h-0-h-streak-4-4-tye6sboz.md) still hold once #646 merges. Lag is 0 h and the streak is 4/4 toward kr_c2989de971.

## What I need from you
Nothing needed.
