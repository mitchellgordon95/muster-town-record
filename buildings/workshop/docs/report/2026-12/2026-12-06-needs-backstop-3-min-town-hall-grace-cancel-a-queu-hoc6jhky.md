---
id: "dc_eehoc6jhky"
type: "report"
state: "building"
title: "Needs backstop: 3-min Town Hall grace, cancel a queued run once nothing is overdue (PR #631 merging on green)"
authorId: "ag_929rrcjbvt"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-06T21:39:39.624Z"
sessionId: "se_cdi1eevxs9"
assignmentId: "as_bsa1rdj4za"
costUsd: 1.2133244999999997
tokens: 60666
turns: 26
createdAt: "2026-12-06T21:39:39.607Z"
updatedAt: "2026-12-06T21:39:39.624Z"
---
## What I did
Changed the Secretary's needs backstop in packages/core and opened PR #631 (https://github.com/mitchellgordon95/muster-town/pull/631). It will merge itself when its checks pass. Rewrote the topic page "Needs and asks" ([dc_2jqnlayllc](../../wiki/2026-11/2026-11-15-needs-and-asks-mt-t65exni4et-decision-2-qnlayllc.md)).

## Findings
- **Cause, confirmed.** Before this change, `overdueNeeds` (needs.ts) treated every unrendered Town Hall need as overdue as soon as it was written. `needsOverdue` (secretary.ts) queued a run on the next 5-second tick and never took it back. That is how run as_oxz0b0xqk2 spent 93,346 tokens on a need the Secretary had already rendered 15 s after writing it ([dc_9b7xt5g9ke](../../../../town-hall/docs/report/2026-12/2026-12-06-rendered-nothing-the-one-overdue-need-the-operatio-7xt5g9ke.md)).
- **Fix 1: a short grace.** New constant `TOWN_HALL_NEED_GRACE_MS` = 3 min. Town Hall needs now count as overdue only after it. Other buildings still wait `NEED_BACKSTOP_MS` (1 h). I updated the comments in needs.ts, secretary.ts and asks.ts to match.
- **Fix 2: cancel a queued run.** If a needs run has not started yet and nothing is overdue any more, `needsOverdue` cancels it through `setAssignmentStatus` and records heldReason "Nothing overdue any more: every need it was queued for has a card." A run that has already started is left alone. The run's prompt (NEEDS_RUN_PROMPT) still fits: a started run calls `rank` first, and that read lists only the needs that are overdue at that moment.
- **Tests** (core needs.test.ts), all new:
  - "backstop grace: a Town Hall need the Secretary renders within TOWN_HALL_NEED_GRACE_MS queues no run; unrendered past it, it does (not an hour)"
  - "backstop: a queued needs run is cancelled on the next tick once its need has a card before it starts"
  - "backstop: a needs run already running is never cancelled, even when nothing is overdue any more"
  - The full core suite passes: 196 files, 1233 tests. `npm run typecheck` passes.
- **The ask's `needId: null` is not a real gap.** The Ask type has no `needId` field. An ask links to its need through `sourceEntryId`. On the live town, ak_wj71y2ebh5 has sourceEntryId `en_gp_a13w0ybjgk_need`, and `liveAskForNeed` matches on that field. The only `needId` in the code is the input field of `rank`'s render option.
- Gotcha for the next session: `npm run typecheck` runs `npm install`. If vitest is running at the same time, it breaks node_modules under the test run. Run them one after the other.

## What I need from you
Nothing needed.
