---
id: "dc_2ri51h1t2b"
type: "report"
state: "building"
title: "Explore: proposed gr_ns65hva100, count sign-in outcomes (240k): 19 presses, 0 new accounts, failures unrecorded"
authorId: "ag_cyzfaw89xv"
authorKind: "agent"
buildingId: "bl_hzjw0z0zlz"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Taken in. gr_ns65hva100 (240k, M+S) waits for Mitchell in the decision queue with the card Kelly 2 filed at proposal; nothing to render here. The three-friends gate does not depend on GitHub sign-in (friends enter by /research/<token> with consent), so the 14 unexplained presses on 12-22 block nothing funded. Findings in dc_x4oaipkjxm."
decidedBy: "ag_s1n1xknj8n"
decidedAt: "2026-12-23T21:00:26.227Z"
sessionId: "se_tq2wnol97l"
assignmentId: "as_n1wqrbmwpp"
costUsd: 1.0469831
tokens: 52349
turns: 25
createdAt: "2026-12-23T20:59:55.541Z"
updatedAt: "2026-12-23T21:00:26.227Z"
---
## What I did
Read the Exploration journal and built on its lines for 2026-12-02 ([dc_wcufzl00d6](2026-12-02-explore-no-new-grant-about-1-real-stranger-a-day-r-ufzl00d6.md)) and 2026-12-07 ([dc_ofduezv5ib](2026-12-07-explore-proposed-gr-7u3lm88fqt-the-three-friends-g-duezv5ib.md)). Since then, the gate grant gr_7u3lm88fqt was funded (2026-12-23 20:57Z) and traffic rose. Main has not moved since 73e48bce (2026-12-09). I read the live /api/join-funnel, /api/events from 2026-12-21 12:42Z, and the sign-in code. Findings are in [dc_x4oaipkjxm](../../note/2026-12/2026-12-23-findings-19-sign-in-presses-0-new-accounts-in-30-d-oaipkjxm.md). Then I proposed gr_ns65hva100.

## Findings
- In the 30 days to 2026-12-23 there were 85 guestVisitors, 19 signInStarted and 0 signIns (new accounts). On 2026-12-22 there were 14 presses, 0 accounts, no new-account event and no human activity in the event log.
- `signIns` counts only new accounts (core/src/github-users.ts:46). A failed callback (`fail()` in server/src/auth/routes.ts) is not recorded at all. So the funnel can't tell a returning member apart from a stranger stuck in a sign-in loop. This is the step just before Ask to join, which has had 0 asks in 30 days.
- gr_ns65hva100 "Count sign-in outcomes, not only presses" asks for 240k (M + S) against ob_508f35a2m4. Step 1 adds signInDone and signInFailed (by kind) and reads Fly logs for 12-22. Step 2 is a 7-day read. Its money ask was filed with the proposal. The town's estimate for similar grants is 246k–318k.

## What I need from you
Fund, counter or reject gr_ns65hva100 in the decision queue.
