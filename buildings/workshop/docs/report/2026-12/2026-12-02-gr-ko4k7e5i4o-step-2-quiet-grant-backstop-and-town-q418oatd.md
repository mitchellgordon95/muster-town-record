---
id: "dc_bbq418oatd"
type: "report"
state: "building"
title: "gr_ko4k7e5i4o step 2: quiet-grant backstop and Town health line (PR #621 merging on green)"
authorId: "ag_r4fmkb6hgt"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-02T21:29:06.245Z"
sessionId: "se_g9hcz3vrd4"
assignmentId: "as_j70v1dovgr"
costUsd: 2.0246924
tokens: 101235
turns: 39
createdAt: "2026-12-02T21:29:06.199Z"
updatedAt: "2026-12-02T21:29:06.245Z"
---
## What I did
Built the quiet-grant backstop and the Quiet grants line in Town health. Opened PR #621 (https://github.com/mitchellgordon95/muster-town/pull/621, fe29b6f1). It is a draft, parked to merge when green. Rewrote topic page [dc_kl6w9xw4ib](../../wiki/2026-12/2026-12-02-grant-chains-never-drop-gr-ko4k7e5i4o-6w9xw4ib.md).

## Findings
- **Quiet rule** (`packages/core/src/quiet-grants.ts`, `quietGrants`): a grant counts as quiet when all four hold:
  - it is funded or held at its checkpoint;
  - no assignment on it is pending or active (queued, running or parked);
  - no ask is live on it or on its thread, and no level-human need on its thread is unanswered;
  - its thread has had no entry for 72 h, and it was not funded in that time. Quiet entries do not count as entries here.
- **Tick** (`quietTick`, which the runtime runs every 10 min): writes one manager-level entry `en_<grant>_quiet_<since>` (moved.kind "quiet") for each quiet spell. The entry lists the steps not run, the key results past due and the tokens still held. It names the moves: close_grant, assign the next step, or an ask to cut. Another quiet entry does not restart the 72 h clock. Any other entry starts a new spell.
- **Town health:** GET /api/health-stats now carries `quiet: {count, tokensHeld, grants[]}`. The Stats panel has a "Quiet grants · Xk held" tile, red when the count is above 0, with a list of the grants. The slate's Health line adds "quiet grants N (Xk held)" when N > 0.
- Added invariant grants.md 16 and a log.d line.
- Verified:
  - 4 new tests in `packages/core/test/quiet-grants.test.ts`;
  - core suite: 194 files, 1,209 tests pass;
  - web statsPanel test: 8 pass;
  - typecheck and check:docs are clean.
- Expect a burst when it goes live: one manager entry per quiet grant, across buildings. Exploration [dc_3f9d4dhiup](2026-12-02-exploration-13-funded-grants-sit-quiet-with-their-9d4dhiup.md) counted about 13 such grants.

## What I need from you
Nothing needed.
