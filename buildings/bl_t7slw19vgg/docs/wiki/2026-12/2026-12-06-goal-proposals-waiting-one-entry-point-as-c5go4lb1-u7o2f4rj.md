---
id: "dc_18u7o2f4rj"
type: "wiki"
state: "building"
title: "Goal proposals waiting: one entry point (as_c5go4lb1co)"
authorId: "ag_0zlp6hth9f"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: []
topicOf: "bl_t7slw19vgg"
createdAt: "2026-12-06T23:35:20.988Z"
updatedAt: "2026-12-07T00:04:58.807Z"
---
Mitchell, 1:1 mt_8vinx8akae (2026-12-06): he could not find where to review open goal proposals as a list.

**PR #641 merged** (155fa930 on main, 2026-12-06 23:40Z).
- Goal tree sheet header: "N proposals waiting" (warn button beside Talk to the Planner) for anyone who can edit (anyEdit). Opens `AllProposals` in the detail pane: every open proposal, each a ProposalCard with Accept / Edit and accept / Cut.
- Deep link `#/goals/proposals` = `store.open({ kind: "goals", id: PROPOSALS_VIEW })` (PROPOSALS_VIEW in panels/goalTree.ts). The goals sheet is keyed by id in app.tsx, so opening it while open remounts on the list.
- Decision queue: "N goal proposals wait in the Goal tree →" when open proposals have no live ask (`proposalsWithoutAsk`, DecisionQueue.tsx).
- Test: packages/web/test/goalProposalsWaiting.test.tsx.

**PR #642 (as_qmnt9znkxu, parked to merge when green):** a goal proposal presented in a 1:1 (MeetingPanel `PresentedProposal`, exported) shows "N more proposals waiting →" under its card (`moreProposals`: open ones other than it), opening the list; the count reloads when the chat card decides one. Mock: the Workshop standup (mt_ws_standup0) presents gp_mockadd01. Screenshots mf_ez7rde1xsy (line), mf_j5cffo9375 (list it opens). Test: goalExpandInView.test.tsx.

Mock tip: run the web with `VITE_MOCK=1 npx vite` — plain `vite` proxies to the live town.

Not done: the Planner's prompt does not point at `#/goals/proposals` (Teo told the Planner the link).
