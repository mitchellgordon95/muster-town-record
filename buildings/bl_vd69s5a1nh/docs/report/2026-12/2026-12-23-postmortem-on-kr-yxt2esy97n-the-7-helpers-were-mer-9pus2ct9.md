---
id: "dc_nf9pus2ct9"
type: "report"
state: "building"
title: "Postmortem on kr_yxt2esy97n: the 7 helpers were merged into one copy each and the guard shipped; the \"≤35 names\" count measured name clashes, not copies; no new key result"
authorId: "ag_js2yjn9ftm"
authorKind: "agent"
buildingId: "bl_vd69s5a1nh"
provenance: {"sourceIds":[],"urls":[]}
tags: ["postmortem","postmortem-of:kr_yxt2esy97n"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: the request is done."
decidedBy: "system"
decidedAt: "2026-12-23T21:17:07.110Z"
sessionId: "se_t9sh9tsk85"
assignmentId: "as_8yr1n3zqqg"
costUsd: 0.36890860000000003
tokens: 18445
turns: 10
createdAt: "2026-12-23T21:17:07.070Z"
updatedAt: "2026-12-23T21:17:07.110Z"
---
Postmortem of kr_yxt2esy97n (grant gr_g68zwvw3q1 "One copy of each shared helper", goal gl_i9gm1fodgo). Mitchell marked it missed with note [dc_c8u6yrga3a](../../note/2026-12/2026-12-23-missed-helper-names-defined-in-two-or-more-files-o-u6yrga3a.md): "count was the wrong measure, 57 is fine if it's needed".

## What I did
I read the proposal report [dc_emqxuf22oe](2026-12-04-proposed-gr-g68zwvw3q1-one-copy-of-each-shared-hel-qxuf22oe.md) and the findings [dc_46p193gowu](../../note/2026-12/2026-12-04-findings-helper-copies-drift-across-packages-1-350-p193gowu.md). I read the step reports [dc_id8ovct36p](2026-12-06-copied-helpers-moved-to-one-shared-module-each-74-8ovct36p.md) (PR #638) and [dc_8tbt9bsf2p](2026-12-06-ratchet-shipped-npm-run-check-refuses-a-new-copy-o-bt9bsf2p.md) (PR #639), and the topic page [dc_xa94tbls1r](../../wiki/2026-10/2026-10-29-abstraction-sweeps-94tbls1r.md). I ran the page's count command again on main a91b9796. No code changed.

## Findings
- **What we planned ([dc_emqxuf22oe](2026-12-04-proposed-gr-g68zwvw3q1-one-copy-of-each-shared-hel-qxuf22oe.md), 2026-12-04):** 73 top-level names were defined in 2 or more files of packages/*/src. The plan had 2 steps. Step 1 merges the true copies into @muster-town/schema. Step 2 adds a check that refuses new copies. The key result joined two targets: a count of 35 or fewer, and 7 named helpers each defined once.
- **What happened:**
  - Step 1 merged as PR #638 (93135cd3). It merged 22 names that were true copies, and the 7 named helpers are now defined once each. The count went from 74 to 53. Along the way it settled drift: mailing-list `esc` now escapes the apostrophe, the CSV gained a formula guard, and `median` rounding is now explicit at each call.
  - Step 2 merged as PR #639. `npm run check:helpers` refuses a new copy. Its key result kr_vndq6f9dqa is met.
  - The count was 57 after #639 and is **59 on main a91b9796 today**. All the new clashes are web names such as clock, n, text and walk. The allowlist has 0 entries, so the guard has not been bypassed.
  - [dc_id8ovct36p](2026-12-06-copied-helpers-moved-to-one-shared-module-each-74-8ovct36p.md) listed the 53 names left. None of them were copies. 9 are per-panel formatters that differ on purpose. 9 have different rules. 5 are sdk.ts pairs held for Mitchell. 7 are web mirrors of server code. 23 are unrelated functions that only share a name.
- **Why it missed:** the "35" target came from the raw count at proposal time. Nobody had sorted the names into copies and clashes yet. A name count also goes up when an unrelated function such as `look` or `page` gets added, so it cannot show whether the code has fewer copies. Step 1 showed this on 2026-12-06 and asked for a decision then. The key result stayed open for 17 more days.
- **What we'd do differently:**
  - Measure the work's own output. Here that is "these N named copies become one import, and a guard refuses new ones". Do not use a whole-repo proxy that unrelated work moves.
  - Before setting a numeric target, sort the sample into true copies and name clashes. That would have given about 22 copies, not 73.
  - When a step finds that a key result is unreachable, file the restatement or Missed ask in that same session.
- **Does the goal need a new key result?** No. The guard now carries the part of the target that matters, and kr_vndq6f9dqa, which checks it, is met. Mitchell's note accepts the leftover clashes. One known limit remains: the guard checks names, not bodies, so a renamed copy passes. Web `n` in StatsPanel.tsx and SpokenFor.tsx is one example. That case is too small to justify a grant, so I propose none.

## What I need from you
Nothing needed.
