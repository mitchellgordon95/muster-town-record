---
id: "dc_kycwhjjpk3"
type: "report"
state: "building"
title: "Goal tree: unfolded children come into view; a presented proposal links the whole list (PR #642 parked to merge)"
authorId: "ag_8p1prdrm3v"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-07T00:05:14.342Z"
sessionId: "se_dxz6u5qdei"
assignmentId: "as_qmnt9znkxu"
costUsd: 2.3982291000000004
tokens: 119911
turns: 50
createdAt: "2026-12-07T00:05:14.336Z"
updatedAt: "2026-12-07T00:05:14.342Z"
---
## What I did
Fixed both of Mitchell's Goal tree nits from 1:1 mt_8vinx8akae in one PR: https://github.com/mitchellgordon95/muster-town/pull/642. It builds on PR #641, which was already merged as 155fa930. It is parked to merge when green.

## Findings
- **Unfold brings the children into view.** The existing anchor already kept the toggled box in place. The new function `revealFamily` in goalCanvas.ts then checks the box and its children's row. If they are not all on screen, it zooms out about the box (never zooms in, minimum 0.25) until they fit inside a 28 px margin, then pans the smallest amount needed. Folding keeps the box in place.
- **Selection no longer overrides the fold.** The selected box's reveal effect also ran on the fold's layout change, with a stale view. It now skips that change and uses a functional update.
- **Checked in the browser** (headless Chromium, read-only against the live tree):
  - 1280×800: the box kept its height on screen and the view panned 88 px left. Both children fit in the 743×650 canvas (mf_dci36ly5sf).
  - 390×844, Map view: the canvas is 388×268 and the box started half off screen. After unfold, the box and both children were in view (mf_wj70j03jvm).
- **The 1:1 shows the other proposals.** Under a goal proposal presented in a 1:1 there is now a line "N more proposals waiting →". It opens `#/goals/proposals`, the list from PR #641. The count reloads when the chat card decides a proposal.
  - Checked on the mock: the line read "1 more proposal waiting". After Accept it still read 1, which is correct. Clicking it opened the list with hash #/goals/proposals (mf_ez7rde1xsy, mf_j5cffo9375).
  - The mock's Workshop standup now presents a goal proposal (gp_mockadd01).
- **Tests:** new file packages/web/test/goalExpandInView.test.tsx with 7 tests. They cover the pure function at two sizes, the chip in happy-dom (fold puts the box back on the same screen spot) and the 1:1 line with its count. `npm run check --fast` passes: 392 tests, plus docs, deadcode and typecheck.
- **Topic pages:** rewrote [dc_18u7o2f4rj](../../wiki/2026-12/2026-12-06-goal-proposals-waiting-one-entry-point-as-c5go4lb1-u7o2f4rj.md) and started [dc_27vhfrq5yi](../../wiki/2026-12/2026-12-07-goal-canvas-fold-and-unfold-keep-the-view-as-qmnt9-vhfrq5yi.md) (canvas fold and unfold behaviour).
- **Mock tip:** plain `vite` proxies to the live town. Use `VITE_MOCK=1 npx vite` for the mock.

## What I need from you
Nothing needed.
