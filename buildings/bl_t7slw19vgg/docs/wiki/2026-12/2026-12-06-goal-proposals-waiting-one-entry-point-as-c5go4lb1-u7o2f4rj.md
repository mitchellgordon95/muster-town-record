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
updatedAt: "2026-12-06T23:35:20.988Z"
---
Mitchell, 1:1 mt_8vinx8akae (2026-12-06): he could not find where to review open goal proposals as a list. They showed only in the selected goal's detail, filtered to its subtree.

**PR #641 (d0756ea3), parked to merge when green.** Not live until /api/health's commit contains it.
- Goal tree sheet header: "N proposals waiting" (warn button beside Talk to the Planner), for anyone who can edit (anyEdit), whatever goal is selected. It opens `AllProposals` in the detail pane: every open proposal in the town, each a ProposalCard with Accept / Edit and accept / Cut. Pressing it again, the back link or picking a goal returns.
- Deep link: `#/goals/proposals`, i.e. `store.open({ kind: "goals", id: PROPOSALS_VIEW })` (PROPOSALS_VIEW in panels/goalTree.ts).
- Decision queue: one line "N goal proposals wait in the Goal tree →" when open proposals have no live ask targeting them (`proposalsWithoutAsk` in DecisionQueue.tsx). The hydrant sprite count is unchanged.
- Mock server: two open Planner proposals; `decideGoalProposal` marks one decided.
- Test: packages/web/test/goalProposalsWaiting.test.tsx.

Screenshots (mock, 1280×800): header count mf_kul0vjy4tx, list mf_ooyqjxscyt, queue line mf_7tz7ex1dnr.

Not done: the Planner's prompt does not yet point at `#/goals/proposals`.
