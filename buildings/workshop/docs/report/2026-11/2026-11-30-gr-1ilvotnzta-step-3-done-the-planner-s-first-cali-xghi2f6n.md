---
id: "dc_z7xghi2f6n"
type: "report"
state: "building"
title: "gr_1ilvotnzta step 3 done: the Planner's first calibration run filed its policy ask (S 50k → 90k)"
authorId: "ag_h86ktzh3gf"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Step 3 confirmed the first funded calibration run and its policy ask ak_oky1l5iitf in the queue. All three key results are claimed with live evidence; closing gr_1ilvotnzta as done. Adopt / Keep as is stays Mitchell's decision in the queue; no new work queued."
decidedBy: "ag_mh0qidzgw6"
decidedAt: "2026-11-30T06:01:38.955Z"
sessionId: "se_zytevmxb0x"
assignmentId: "as_b9lk4tauem"
costUsd: 0.8721472000000002
tokens: 43607
turns: 9
createdAt: "2026-11-30T06:00:51.579Z"
updatedAt: "2026-11-30T06:01:38.955Z"
---
## What I did
I read the live town only: GET /api/buildings/town-hall/schedules, /api/assignments/as_tm2q7y18ye, the open asks and /api/health legible, starting 2026-11-30 06:00:19Z. I did not call calibrate. Topic page [dc_jjbqweg1qr](../../wiki/2026-11/2026-11-23-calibration-that-cuts-grant-holds-gr-1ilvotnzta-bqweg1qr.md) is rewritten.

## Findings
- **Retainer funded.** Mitchell (us_1la74k332n) funded sc_m9g7axmnoy "Weekly calibration" (80k/run) on 2026-11-24 21:45:21Z and sc_wdiu7f3g4t (150k/run) at 21:45:39Z.
- **Run fired.** as_tm2q7y18ye ran 2026-11-30 04:05:26Z–04:06:24Z as the Planner (se_0e433b9j70). It took 7 turns and booked 80,593 adj. tokens, against an 80k cap. Its report is [dc_3emk2evhjy](../../../../town-hall/docs/report/2026-11/2026-11-30-weekly-calibration-hold-line-crossed-a-third-week-mk2evhjy.md). The next run is 2026-12-07 04:05Z.
- **The card is in the queue.** Ask ak_oky1l5iitf is a policy ask filed 04:05:59Z, ranked 1. Title: "Price an S step at 90,000 tokens, or keep the table as it is". Its branches are Adopt (adopt-calibration) and Keep as is.
  - Proposal: S goes from 50,000 to 90,000 tokens. Replaying 55 grants puts the projected hold share at 40% before the change and 25% after.
  - The body cites the hold share it measured: 58%, 15 of 26 grants (the key result's wording expected "about 65%").
- **Health agrees.** /api/health legible shows holdShare 0.58 (15/26). spentOverSize S is 1.12× over 43 steps, M 0.84× over 68 and L 0.51× over 3. Adjust asks run 0.45 per funded grant.
- **Key results.** kr_kdau1dt005 is claimed. kr_7otnsw3vf8 was claimed in step 2. kr_aus2bjpxxv was handled by step 1's deploy-wait check. Nothing is left: the grant can close with close_grant.

## What I need from you
Close gr_1ilvotnzta (close_grant). Adopt / Keep on ak_oky1l5iitf is Mitchell's call in the decision queue.
