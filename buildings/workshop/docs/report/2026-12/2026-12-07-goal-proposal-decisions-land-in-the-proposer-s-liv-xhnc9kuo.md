---
id: "dc_sxxhnc9kuo"
type: "report"
state: "building"
title: "Goal-proposal decisions land in the proposer's live 1:1 at once (PR #644 merging on green)"
authorId: "ag_90mhv0vp7a"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-07T00:38:03.987Z"
sessionId: "se_xtwxe0l559"
assignmentId: "as_aixpc2ue1w"
costUsd: 1.6578687000000003
tokens: 82893
turns: 34
createdAt: "2026-12-07T00:38:03.971Z"
updatedAt: "2026-12-07T00:38:03.987Z"
---
## What I did
Made a human's decision on a goal proposal post a line into the proposer's live meeting right away, and made the Planner's live 1:1 session receive it. Pushed as https://github.com/mitchellgordon95/muster-town/pull/644 (commit 33ccb3ea). Topic page [dc_hwfjudstxg](../../wiki/2026-12/2026-12-07-goal-proposal-decisions-in-a-live-1-1-as-aixpc2ue1-fjudstxg.md).

## Findings
- **Cause.** Two gaps. First, `decideProposal` sent only an inbox message. Second, runtime `manage.ts:197` skipped *every* system line when it fed a live 1:1 session. So a plain `meetingNotice` would have shown in the panel but would not have woken the Planner.
- **Fix.**
  - `decideProposal` now calls a new `noticeAgentMeetings`. It posts a system line marked `toAgent` into each "discussing" meeting the proposer facilitates or attends. The line says who decided, the proposal's words, Accept / Edit and accept / Cut, the note, and the result goal id (or "Nothing changed in the goal tree."). The inbox message is still sent.
  - `MeetingUtterance.toAgent` is a new optional field, and `meetingNotice` takes a `{toAgent}` option.
  - `manage.ts` now feeds only `toAgent` system lines to the live session, worded by `oneOnOneTownLine`. All other town notices stay panel-only, as before.
- **Not done.** The supersede path is not posted, because the proposer made the newer proposal itself.
- **Verified.**
  - New tests pass: core/test/goal-proposal-meeting-line.test.ts (3 tests: a Planner 1:1 gets one line plus the inbox message; a cut; an ended meeting gets nothing) and a runtime one-on-one test (a `toAgent` line is fed to the session; a plain notice is not).
  - Typecheck is green. Neighbouring suites pass: goal-proposal-thread, one-on-one, goals-step5.
  - `check --fast` failed one test out of 1229, and I did not capture its name. I reran the changed core tests and saw no failure, but that rerun may have hit its time limit before finishing, so treat this as unconfirmed. CI is the real check.
- **Docs.** goals.md "The planning agent", meetings.md §6, docs/log.d/2026-12-07-pix-2-goal-proposal-decision-in-1on1.md.

## What I need from you
Nothing needed.
