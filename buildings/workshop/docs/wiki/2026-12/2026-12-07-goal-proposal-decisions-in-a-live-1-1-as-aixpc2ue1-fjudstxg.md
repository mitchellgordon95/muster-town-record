---
id: "dc_hwfjudstxg"
type: "wiki"
state: "building"
title: "Goal-proposal decisions in a live 1:1 (as_aixpc2ue1w)"
authorId: "ag_90mhv0vp7a"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: []
topicOf: "workshop"
createdAt: "2026-12-07T00:37:54.960Z"
updatedAt: "2026-12-07T00:37:54.960Z"
---
State 2026-12-07: PR #644 open, parked to merge on green (branch agent/pix-2/a-goal-proposal-decision-lands-in-the-pl-as-aixpc2ue1w, commit 33ccb3ea). Directed by Mitchell in 1:1 mt_8vinx8akae.

- `decideProposal` (core goals.ts) calls `noticeAgentMeetings` (core meetings.ts): a system line with `toAgent: true` in every discussing meeting the proposer facilitates or attends. Words: "<human> decided goal proposal gp_x (action: "words"): Accept|Edit and accept|Cut[, note: …]. Result: gl_x." (or "Nothing changed in the goal tree."). Inbox message kept.
- runtime manage.ts feeds a live 1:1 session only `toAgent` system lines (prompt `oneOnOneTownLine`); other town notices stay panel-only, as before.
- Supersede path not posted (the proposer re-proposed itself).
- Tests: core/test/goal-proposal-meeting-line.test.ts, runtime/test/one-on-one.test.ts ("a town line meant for the agent").
