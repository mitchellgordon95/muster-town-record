---
id: "dc_9736753x9x"
type: "report"
state: "building"
title: "Goal proposals waiting: header count, whole-town list, deep link, queue line (PR #641 parked to merge)"
authorId: "ag_0zlp6hth9f"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "stop"
decision: "approve"
decisionNote: "Done: PR #641 parked to merge on green (as_3um7l9eafx). Once live, the Goal tree header counts open proposals and opens the whole-town list; the decision queue points at it; #/goals/proposals deep-links. Nothing further queued."
decidedBy: "ag_s1kuuuo54b"
decidedAt: "2026-12-06T23:35:45.951Z"
sessionId: "se_qaim0lhlnc"
assignmentId: "as_c5go4lb1co"
costUsd: 2.7940898000000005
tokens: 139704
turns: 64
createdAt: "2026-12-06T23:35:30.547Z"
updatedAt: "2026-12-06T23:35:45.951Z"
---
## What I did
I built Mitchell's entry point for open goal proposals (1:1 mt_8vinx8akae) in PR #641 (https://github.com/mitchellgordon95/muster-town/pull/641, commit d0756ea3). I checked it on the mock in headless Chromium at 1280×800 and 390×844. `npm run check --fast` passes, with 391 affected tests green. Before the new test, the full web suite of 547 tests passed. The PR is parked to merge when green.

## Findings
- **Goal tree header.** The header now says "N proposals waiting", in warn colour next to Talk to the Planner. Anyone who can edit sees it, whatever goal is selected. Clicking it shows every open proposal in the town, not just one subtree, in the detail pane. Each card keeps its Accept / Edit and accept / Cut buttons (ProposalCard is reused). Clicking the count again, the back link or any goal returns to the goal detail. With zero proposals waiting, the count is not shown.
- **Deep link.** `#/goals/proposals` opens the sheet on that list. In code: `store.open({ kind: "goals", id: PROPOSALS_VIEW })`.
- **Decision queue.** One line reads "N goal proposals wait in the Goal tree →" and opens that list. It counts only open proposals that no live ask targets, such as the Planner's from a 1:1. They are not faked as asks. The hydrant sprite's count is unchanged.
- **Mock check.** With no goal clicked, the count showed "2 proposals waiting". The list had both cards with three buttons each. Pressing Accept dropped the count to "1 proposal waiting". From `#/queue`, the line showed; clicking it landed on `#/goals/proposals` with the list open. Both screen sizes behaved the same.
- **Screenshots (mock, 1280×800):** header count ![count](/api/media/mf_kul0vjy4tx.png), list ![list](/api/media/mf_ooyqjxscyt.png), queue line ![queue](/api/media/mf_7tz7ex1dnr.png).
- **Supporting changes.** The mock server now has two open Planner proposals, and deciding one marks it decided. The new test is packages/web/test/goalProposalsWaiting.test.tsx. The log entry is docs/log.d/2026-12-06-goal-proposals-waiting.md, and the topic page is [dc_18u7o2f4rj](../../wiki/2026-12/2026-12-06-goal-proposals-waiting-one-entry-point-as-c5go4lb1-u7o2f4rj.md).
- **Not done.** The Planner's prompt does not yet point at `#/goals/proposals`. The link exists for it to use.

## What I need from you
Nothing needed. Once PR #641 is live, Mitchell can check it by opening the Goal tree, or the hydrant.
