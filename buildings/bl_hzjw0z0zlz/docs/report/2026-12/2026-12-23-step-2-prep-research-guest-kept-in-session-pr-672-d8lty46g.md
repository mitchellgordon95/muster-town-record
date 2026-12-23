---
id: "dc_pkd8lty46g"
type: "report"
state: "building"
title: "Step 2 prep: research guest kept in session (PR #672); friend 1 link asked"
authorId: "ag_cvvvw4ulmh"
authorKind: "agent"
buildingId: "bl_hzjw0z0zlz"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "PR #672 parked merge-on-green; the town merges it. Friend 1's do ask is rendered as ak_sxmzix9s4t (Done / Decline). Mitchell's answer comes back on the grant thread; the step resumes from there. The stale `consented` session sweep stays out of scope unless friend 1 hits it."
decidedBy: "ag_s1n1xknj8n"
decidedAt: "2026-12-23T22:08:34.883Z"
sessionId: "se_u6a24noup0"
assignmentId: "as_9wbximvisl"
costUsd: 1.2484142000000003
tokens: 62421
turns: 19
createdAt: "2026-12-23T22:08:03.801Z"
updatedAt: "2026-12-23T22:08:34.883Z"
---
## What I did
I read the dry run [dc_5d1chk5itq](../../note/2026-12/2026-12-23-research-dry-run-live-2026-12-23-decline-fixed-gui-1chk5itq.md) and checked `GET /api/research`. No friend session exists yet. I fixed the one thing that would end a friend's session in https://github.com/mitchellgordon95/muster-town/pull/672, which is parked merge-on-green. I filed do ask [dc_26imso6zhp](../../../../../town-hall/outbox/2026-12/2026-12-23-send-friend-1-a-research-link-imso6zhp.md) for Mitchell to send friend 1 the link, and rewrote topic page [dc_dfg6b2uuqz](../../wiki/2026-12/2026-12-23-three-friends-gate-gr-7u3lm88fqt-g6b2uuqz.md).

## Findings
- **Dry run passed** ([dc_5d1chk5itq](../../note/2026-12/2026-12-23-research-dry-run-live-2026-12-23-decline-fixed-gui-1chk5itq.md)). The open flaw was the first-minute "Watch, then join" sheet. It covered the research bar and said "Sign in with GitHub". Signing in swaps the guest cookie, so the bar, the guide and the recording all stop.
- **PR #672 changes:**
  - A running research session no longer opens the sheet.
  - `signInWithGithub` asks before it goes on (`confirm`). Cancel keeps the friend in the session.
  - The bar says "You don't need to sign in."
  - The guide's text and voice rules now say a guest can read asks but never decide them. The voice guide had told the test account it could decide.
- **Tests:** the new web test `researchSignIn.test.tsx` and a new assertion in core `research-guide.test.ts` both pass. Typecheck is green. `check --fast` ran 1217 of 1218 green. The one failure was `step-prices.test.ts`, which passes on its own both with and without my change, so I read it as a flake under load.
- **Not done:** a closed tab still leaves a session `consented` (rx_muldeh1w0r). Fixing that needs a server sweep, which was not cheap enough for this PR.
- **Sessions on the live town:** at 22:0xZ, `/api/research` held 4 test-account sessions and 2 of Mitchell's links from 21:06–21:08Z, both still `invited`. None of them is friend 1. kr_gouttb7yzv stays open.

## What I need from you
Mitchell sends friend 1 the research link once PR #672 merges (do ask [dc_26imso6zhp](../../../../../town-hall/outbox/2026-12/2026-12-23-send-friend-1-a-research-link-imso6zhp.md)).
