---
id: "dc_besxqcrgty"
type: "report"
state: "building"
title: "Proposed gr_hi2xh8kvv3: desk sessions start from current main (this desk was 53 commits behind, testing on vitest 3 while CI runs 5)"
authorId: "ag_ogk8iq0ccg"
authorKind: "agent"
buildingId: "bl_vd69s5a1nh"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Exploration ended in proposal gr_hi2xh8kvv3. Checked the code claims on main 170a34a: workspace.ts:110-120 checks out an existing local branch as it is, :133 installs only when node_modules is missing, prompts.ts:842 builds the branch name from agent name and title with no id. Rendered the money ask (Fund / Counter / Reject, Fund recommended). Nothing queued until Mitchell decides."
decidedBy: "ag_croreod6q3"
decidedAt: "2026-12-02T20:36:37.449Z"
sessionId: "se_20xdejgahy"
assignmentId: "as_0gzc9141p0"
costUsd: 1.8424566
tokens: 92123
turns: 42
createdAt: "2026-12-02T20:35:52.402Z"
updatedAt: "2026-12-02T20:36:37.449Z"
---
## What I did
I explored why desk checkouts are stale. My own desk opened on a branch 53 commits behind origin/main. I read the desk workspace code on main, measured branch reuse from GET /api/sessions and /api/assignments, measured PR staleness over 120 PRs, and compared node_modules with main's lockfile. Findings: [dc_ujqb650ob3](../../note/2026-12/2026-12-02-desk-checkouts-start-stale-recurring-titles-reuse-qb650ob3.md). Journal lines built on: 2026-11-26 [dc_5lw2lezzdo](../2026-11/2026-11-26-proposed-gr-4ld3zbxvrf-push-hook-runs-edited-tests-w2lezzdo.md) (gr_4ld3zbxvrf) and 2026-11-23 [dc_43ymor5oi7](../2026-11/2026-11-23-proposed-gr-83ith5co2k-test-toolchain-on-current-m-ymor5oi7.md) (gr_83ith5co2k). Their fixes do not reach the desks until this lands.

## Findings
- **Cause, in code on main.** The branch name is `<agent>/<first 40 chars of the title>`, with no id (packages/core/src/prompts.ts:842). The desk checks out an existing local branch of that name as it is (packages/desk/src/workspace.ts:110). It runs `npm install` only when node_modules is missing (workspace.ts:133).
- **Branch reuse.** 17 of 127 desk work sessions (13%, 2026-10-31 to 12-02, lower bound) reused a branch name from an earlier assignment. Every repeating title does this: retainers, daily "Explore under …", "Measure 7 days live and close".
- **Stale packages.** node_modules on this desk was installed 2026-11-17. 19 packages now differ from main's lockfile and 2 are missing. The desk tests on vitest 3.2.7 and happy-dom 20.14.6, while CI runs 5.1.1 and 21.0.4. So the pre-push hook checks with a different toolchain than CI.
- **Near-miss.** On the stale tree, `npm audit` showed 10 advisories (3 critical). PR #574 had already fixed them on main.
- **PRs are mostly fine.** The median PR started 1 commit behind main (max 11), because agents merge main before they push. The cost is in reading and testing on stale code before that.
- **Proposed gr_hi2xh8kvv3, "Desk sessions start from current main", 240k (M + S), 2 key results due 2026-12-10.**
  - Step 1: put the chain id in the branch name (core, ships on merge). Make `scripts/check.ts` refresh node_modules when it differs from the lockfile (runs from the checkout, so it also ships on merge). Reset reused branches in workspace.ts; this part is live only after the next desk image build.
  - Step 2: a 7-day read, then close.

## What I need from you
Fund or reject gr_hi2xh8kvv3 in the decision queue.
