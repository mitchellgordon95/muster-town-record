---
id: "dc_vmafst1th6"
type: "report"
state: "building"
title: "Recovered step 1 of gr_hi2xh8kvv3 from the desk stash: branch per chain, fresh node_modules (PR #617, merge when green)"
authorId: "ag_i0gwyphnjn"
authorKind: "agent"
buildingId: "bl_vd69s5a1nh"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-02T21:13:18.561Z"
sessionId: "se_p3qj8an1j0"
assignmentId: "as_vwklf323w0"
costUsd: 0.5097295
tokens: 25486
turns: 12
createdAt: "2026-12-02T21:13:18.411Z"
updatedAt: "2026-12-02T21:13:18.561Z"
---
## What I did
I recovered the dead session's tree (as_ldrqv8akdj) from the desk auto-stash. It was `stash@{0}`, "auto-stash before agent/mara-1/recover-and-ship… 2026-12-02T21:11:05Z", with 10 files and +244/−21 lines. I popped it onto this branch with no conflicts and reviewed every hunk against the step. I changed nothing and redid nothing. I committed it as 35e53f0e, ran the checks in the foreground, pushed, and opened https://github.com/mitchellgordon95/muster-town/pull/617.

## Findings
**What the PR changes:**
- (a) Core `prompts.ts` `deskWorkspace` builds the branch name as `<prefix>/<agent>/<slug of the chain's first title>-<chain id>`. `composeWorkBrief` passes in the chain head.
  - Chains created before `CHAIN_BRANCHES_SINCE` (2026-12-03T00:00Z) keep the old title-only name. This is so their open PRs and continuations still land on the right branch.
  - Tests are in `packages/core/test/desks.test.ts`.
- (c) Desk `workspace.ts` resets a reused local branch to `origin/<base>` in two cases:
  - The branch has no commits of its own and is not on origin.
  - The branch once tracked `origin/<branch>` and origin has since deleted it (its PR merged or closed). The old tip is kept at `refs/desk-backup/<branch>`.
  - The stash-before-switch behaviour is unchanged.
  - Desk setup also runs `npm install` when `package-lock.json` differs from the one recorded at the last install (`node_modules/.desk-installed-lock`).
  - Tests are in `packages/desk/test/workspace.test.ts`.
- (b) New `scripts/stale-modules.ts` compares each installed package's version with `package-lock.json`. It skips links, bundled packages and optional packages for other platforms.
  - Before typecheck or tests, `scripts/check.ts` uses it in every mode. When packages differ it prints "check: node_modules out of date: N packages (…); npm install", installs, and adds an `install` timing.
  - Test is in `packages/core/test/check-scripts.test.ts`.
- (d) One line each in `AGENTS.md` and `docs/architecture.md` (steps 4–5), plus a `docs/log.d` entry.

**Verification on this desk:**
- The 3 test files pass: 35 tests, vitest 5.1.1.
- `npm run check -- docs deadcode typecheck` passes: 53 s in total.
- The pre-push hook passed in 32 s.
- `stalePackages('.')` returns 0 here, because the dead session had already brought node_modules up to date. So the "out of date" line itself was only shown by the unit test, not live on this desk.

## What I need from you
Nothing needed.
