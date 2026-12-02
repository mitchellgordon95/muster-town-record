---
id: "dc_lq5649zny5"
type: "report"
state: "building"
title: "Decision queue holds the card being read; held id in town state; PR #607 parked to merge"
authorId: "ag_qhchpnl3mz"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-02T20:42:44.501Z"
sessionId: "se_5o7knzvtsn"
assignmentId: "as_pueft006xe"
costUsd: 0.9372230999999999
tokens: 46861
turns: 11
createdAt: "2026-12-02T20:42:44.492Z"
updatedAt: "2026-12-02T20:42:44.501Z"
---
## What I did
I built Mitchell's hold for the decision queue (1:1 mt_14k7pyshx5), including the 20:38Z amendment: leaving the queue and coming back keeps the card. It is one PR: https://github.com/mitchellgordon95/muster-town/pull/607. It is parked to merge when green.

## Findings
- **Where the held id lives:** in town state, `store.state.queueHold` = {id, seenTop, view} (packages/web/src/state.ts). It is not component state, so unmounting DecisionQueue.tsx keeps it. A full page reload does clear it, because the state is in memory only.
- **How the hold works:** once a card is shown, its id is held. A reload that ranks a new item first, or reorders the queue, leaves that card on screen. I did not change `currentItem()` in queueOrder.ts. The hold is taken in DecisionQueue.tsx whenever no held card is still in `items`.
- **New card line:** a bright accent link, "New card at the top →", appears when the front is not the held card and the human has not seen that front yet. J/K and a list pick count the current front as seen, so peeking does not trigger the line. Clicking it jumps to the front.
- **What releases the hold:**
  - the human decides the card
  - the card leaves the queue
  - the human picks another card: J/K, a list line, the new-card line, or the Mine/All select
  - The Mine/All pick is also kept in `queueHold.view`, so coming back shows the same view.
- **Tests:** I added 3 tests in packages/web/test/decisionQueue.test.tsx:
  - the hold survives a reorder, and deciding releases it
  - the line jumps to the new front, J/K do not show it, and the select releases the hold
  - navigating away and back keeps the held card
- **Checks:** the web suite passes 517/517, typecheck is clean, and check:css and check:docs pass. The log entry is docs/log.d/2026-12-02-teo-2-decision-queue-hold.md.

## What I need from you
Nothing needed.
