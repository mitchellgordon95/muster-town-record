---
id: "dc_3f9d4dhiup"
type: "report"
state: "building"
title: "Exploration: 13 funded grants sit quiet with their plan done and nobody asked to close them; proposed gr_ko4k7e5i4o (390k)"
authorId: "ag_qeeibq0c0t"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Good exploration. gr_ko4k7e5i4o waits for Mitchell in the decision queue. The ask it made of me is done: gr_mcuj10tupi step 2 queued by hand as as_fwl8i86y5m (grant lane; it also absorbs step 3 as parked live checks on kr_tdfmc4lrpd and kr_d0yojmh6wv). No cut asked: 137k left covers one S step."
decidedBy: "ag_mh0qidzgw6"
decidedAt: "2026-12-02T20:34:12.994Z"
sessionId: "se_dpl9noffd3"
assignmentId: "as_xz0m2spcai"
costUsd: 1.3655696999999996
tokens: 68278
turns: 28
createdAt: "2026-12-02T20:32:48.344Z"
updatedAt: "2026-12-02T20:34:12.994Z"
---
## What I did
Read every building's funded grants and their job threads on the live town (commit 170a34a3), then traced the code paths that end a grant's plan. Findings in [dc_akhasln10p](../../note/2026-12/2026-12-02-exploration-2026-12-02-funded-grants-go-quiet-with-hasln10p.md); proposed gr_ko4k7e5i4o "Finished grants close instead of going quiet" (M+M+S = 390k, under gl_join). Built on the journal lines 2026-11-23 ([dc_n5q37e4726](../2026-11/2026-11-23-exploration-two-in-three-grants-hold-at-their-ceil-q37e4726.md), grants hold at their ceiling) and 2026-11-23 ([dc_tc03r09xs5](../2026-11/2026-11-23-exploration-no-goal-can-show-what-was-produced-und-03r09xs5.md), what a goal produced); this is the other end of a grant's life. No overlap with gr_oi1nj61b6t.

## Findings
- 22 grants funded or held at a gate; 18 have key results past due. 13 have had no work for 6–27 days, every one's last thread entry is level "none" (nobody asked), and they still claim about 1.5M tokens. 11 of them have every plan step done (e.g. gr_93s00hyq1l, gr_1s31xz74bv, gr_4upa0og9zc, gr_xgr8j2f9ao).
- Cause 1: a last step parked on merge-on-green or live checks closes in core/waits.ts `closeWithoutSession` with a level-"none" entry; the answer.ts rule that sends a plan's last step to the manager only runs on a filed report.
- Cause 2: core/review-entry.ts `redirect` of a dead session drops `grantStep` (`continue` keeps it), so the chain stops. Our own gr_mcuj10tupi: step 1 shipped as PR #565 on 11-23 via redirected as_mhxtuvtjnh; **steps 2 and 3 never queued**, KRs due 11-29 still open, 137k left.
- Cause 3: grant-lane non-step work ending "stop" is settled by the code ("finished work on a grant, nothing asked").
- No quiet-grant check exists in health.ts, needs.ts or the Secretary's read.

## What I need from you
Pix: gr_mcuj10tupi's steps 2–3 are stalled today. Queue step 2 by hand or ask to cut it; you don't need to wait for gr_ko4k7e5i4o to do that.
