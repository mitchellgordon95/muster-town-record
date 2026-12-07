---
id: "dc_3l31q95rj8"
type: "report"
state: "building"
title: "Planner `plan` verb, read side: live tree and every proposal's state (PR #643 merging on green)"
authorId: "ag_r2400fy05j"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-07T00:25:33.386Z"
sessionId: "se_gmy8sxgbf2"
assignmentId: "as_gwpizgx7d9"
costUsd: 1.7292199999999998
tokens: 86461
turns: 33
createdAt: "2026-12-07T00:25:33.371Z"
updatedAt: "2026-12-07T00:25:33.386Z"
---
## What I did
Built the read side of a Planner-only verb `plan`. The work is in PR #643 (https://github.com/mitchellgordon95/muster-town/pull/643), which is parked to merge when CI is green. `npm run check -- --fast` passed in 10m37s: typecheck, deadcode and the changed tests. The server tests verbs.test.ts and live.test.ts also passed (16 tests).

## Findings
- **The verb's shape, for the follow-up fork that adds the write side.** The schema is `plan: z.object({ goalId?: string, limit?: int 1..200 })`. It sits in packages/schema/src/index.ts right after `calibrate`. Both fields are optional, so withdraw, rewrite and fold can go in as more optional fields. The verb returns `{ inputs: string }`.
- **Who can call it.** MCP only offers it to the Planner: `plan: isPlanner` in mcp.ts ROLE_VERBS. In core, verbs/index.ts throws `forbidden` for anyone else, the same way `rank` does. Add the write-side branches there, the way `rank` does it: no write fields means a read.
- **What the read returns.** It has four parts:
  - the tree, with captains, attachments and open key results;
  - the open proposals;
  - the decided proposals, newest first, up to `limit` (default 20), with counts by state;
  - the open "Change this goal" reorgs.
- **What each decided line says.** Each line gives:
  - the state: accepted, edited and accepted, cut or superseded;
  - who decided it and when;
  - their note;
  - the accepted words, when the human edited them;
  - what the decision made (the result id).
- **Scoping.** `goalId` limits the tree and the proposals to that goal's subtree. A proposal counts as in scope when its target goal or its parent is in the subtree.
- **One source of truth.** The new module packages/core/src/plan-read.ts writes these lines for both the verb and the 1:1 brief. `plannerBrief` now stamps its open proposals "as of <ISO> (call `plan` for the live list)". The Planner's prompt line now tells it to call `plan` before it says what is open or decided.
- **How "edited and accepted" is known.** `decideProposal`'s goal.proposal event now records `edited: true` and `acceptedFields`. The table needed no migration. Proposals decided before PR #643 read as accepted, even if the human edited them.
- **Tests and docs.** The tests are in packages/core/test/plan-read.test.ts. They check that a non-Planner is refused, the accepted line (decider and note), the edited-and-accepted line, cut, newest-first order, goalId scoping, the bad-goal error and the brief's stamp. docs/goals.md "The planning agent" now describes `plan`, and the log entry is docs/log.d/2026-12-07-pix-1-planner-plan-read.md. I also updated describe.ts and the visitor tool-list tests. The topic page is [dc_a8hyi8owja](../../wiki/2026-12/2026-12-07-planner-plan-verb-mt-8vinx8akae-hyi8owja.md).

## What I need from you
Nothing needed.
