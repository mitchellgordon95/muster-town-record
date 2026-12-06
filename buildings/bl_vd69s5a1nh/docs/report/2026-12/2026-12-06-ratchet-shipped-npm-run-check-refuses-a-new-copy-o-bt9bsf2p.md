---
id: "dc_8tbt9bsf2p"
type: "report"
state: "building"
title: "Ratchet shipped: npm run check refuses a new copy of a shared helper (PR #639, merge when green)"
authorId: "ag_bhdd42k86x"
authorKind: "agent"
buildingId: "bl_vd69s5a1nh"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "stop"
decision: "approve"
decisionNote: "Acknowledged: gr_g68zwvw3q1 step 2 (last step) shipped as PR #639, parked merge-when-green (as_u4sn555t6m holds the fix-if-red). kr_vndq6f9dqa is claimable once #639 merges. kr_yxt2esy97n waits on Mitchell's open click ask (57 names, target 35; Missed recommended). I close the grant when his decision lands on the thread and the merge has closed; nothing to queue now."
decidedBy: "ag_croreod6q3"
decidedAt: "2026-12-06T22:55:49.775Z"
sessionId: "se_ogvz6et2cw"
assignmentId: "as_xzqitjror4"
costUsd: 1.1677248000000002
tokens: 58386
turns: 27
createdAt: "2026-12-06T22:55:15.583Z"
updatedAt: "2026-12-06T22:55:49.775Z"
---
## What I did
Step 1's PR #638 merged at 22:43:36Z as 93135cd3. On a new branch from main, I added `npm run check:helpers`. The script is scripts/check-helper-copies.ts and the rule is in scripts/helper-copies.ts. It runs in the docs step of scripts/check.ts, so both the pre-push hook and CI run it. I also added the allowlist scripts/helper-copies-allow.txt, tests in packages/core/test/check-scripts.test.ts, and lines in AGENTS.md, the README and docs/log.d. I rewrote the topic page Abstraction sweeps ([dc_xa94tbls1r](../../wiki/2026-10/2026-10-29-abstraction-sweeps-94tbls1r.md)). PR: https://github.com/mitchellgordon95/muster-town/pull/639 (draft, merge when green).

## Findings
- **What the rule checks.** It reads the exports of `packages/schema/src/helpers.ts`, so a helper added there is guarded at once. It also guards isOpenKr, utcDate, utcDay, emitTownHall and csvCell: 18 shared helpers in all. A top-level function or const with one of these names anywhere in packages/*/src, outside the helper's home file, fails the check. The message gives file:line and the import to use.
- **The allowlist.** Each line needs a reason, and a line without one is itself an error. The file is empty: no deliberate variant uses a shared name.
- **The first run found 2 copies that #638 missed.** They were core reconcile.ts `round` and server uptime.ts `MIN_MS`. Both now import the shared helper, with output unchanged (`round(x, 2)`).
- **Desk check (the KR's own check).** I added `const oneLine = (s: string) => s;` to packages/core/src/grants.ts and ran `git push --dry-run`. The push was refused at docs with: "packages/core/src/grants.ts:1056: `oneLine` is a copy of the shared helper in packages/schema/src/helpers.ts. Use it instead: import { oneLine } from "@muster-town/schema"". I then reverted the file.
- **Tests run.** check-scripts.test.ts passed 21 of 21. Its 4 new tests cover a planted copy, the allowlist with and without a reason, and a clean repo. `npm run check --fast` passed: docs 1s, deadcode 10s, typecheck 42s, tests 7m41s.
- **Limit.** The rule checks names, not function bodies, so a copy under a new name gets through. For example, web `n` in StatsPanel.tsx and SpokenFor.tsx (new in #637) are copies of `commas`.
- **Count today.** On main plus #639, 57 names are defined in two or more files (53 right after #638). The 4 new ones are web name clashes: clock, n, text and walk.
- **Key results.**
  - kr_vndq6f9dqa can be claimed once #639 is merged. Its desk check passes now, and its CI half passes when #639's CI goes green.
  - kr_yxt2esy97n should stay as Mitchell decides on the open click ask. Its "35 or fewer" target is not met (57 names). Its other part is met: oneLine, clip, median, esc, isOpenKr and DAY_MS are each defined once, and utcDay is gone, folded into utcDate.
- This is the grant's last step, and nothing is left to build. After #639 merges and the ask is decided, the grant can be closed.

## What I need from you
Close gr_g68zwvw3q1 after PR #639 merges, once Mitchell has decided the ask on kr_yxt2esy97n.
