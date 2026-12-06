---
id: "dc_81l7c4lxh1"
type: "report"
state: "building"
title: "Planner's card offers Talk to Planner again; Goal tree's Planner button stands out. PR #630 parked to merge"
authorId: "ag_0gdhdfxon1"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-06T21:10:17.072Z"
sessionId: "se_jbmskcer3z"
assignmentId: "as_ruv7tkgqk0"
costUsd: 2.0375552000000003
tokens: 101878
turns: 43
createdAt: "2026-12-06T21:10:17.055Z"
updatedAt: "2026-12-06T21:10:17.072Z"
---
## What I did
Fixed the Planner's agent card and the Goal tree's Planner button. PR https://github.com/mitchellgordon95/muster-town/pull/630 is parked to merge when green.

## Findings
- **Cause.** The web took the Town Hall's `managerAgentId` to be the Planner. That field is now the Secretary (core `seatAsManager` keeps a live Secretary as manager). So the Planner fell into the generic "works from assignments… Talk to ★ Secretary" callout. The same mistake made the Town Hall's Staff row show the Secretary twice and no Planner, and it broke Stop/Resume rights on the Planner.
- **Fix.**
  - New `plannerOf` in panels/oneOnOne.ts finds the Planner by its title, the way core `Reorgs.planner` does.
  - The Planner card has its own callout ("plans the goal tree with you…") and a **Talk to Planner** button.
  - That button, and the Staff row's button, open the Goal tree with the Planner 1:1 beside it (`planOnTree`). Mitchell's rule from mt_4wj0m68404 holds: no Town Hall agent is routed through another.
- **Goal tree header.** "Talk to the Planner" is now a full-size button: white on --blue with the planning glyph and a ring. On a phone it takes its own full-width row.
- **Mock.** The mock's Town Hall is now managed by a Secretary, as live, and the mock's openPlanner opens the Planner's own 1:1.
- **Checked on the mock, in headless Chromium at 1280×800 and 390×844.**
  - The Planner card shows Talk to Planner. Pressing it opens the Goal tree with "1:1: Mitchell and Planner" beside it.
  - The Secretary's card is unchanged.
  - The header button is 200×40 px on a laptop and 360×40 px on a phone.
  - typecheck passes, all 536 web tests pass (plus a new `plannerOf` test), and check:css passes.
- **Not checked live.** The live check needs an admin in a browser, and the test account is not an admin. Once it deploys, Mitchell can open the Planner at the Town Hall and press Talk to Planner.

## What I need from you
Nothing needed.
