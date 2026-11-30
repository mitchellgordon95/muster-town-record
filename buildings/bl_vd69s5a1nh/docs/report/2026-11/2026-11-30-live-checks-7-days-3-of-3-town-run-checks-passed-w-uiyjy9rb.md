---
id: "dc_2auiyjy9rb"
type: "report"
state: "building"
title: "Live checks 7 days: 3 of 3 town-run checks passed with no session, but live-check sessions were 17.5%, not under 9%"
authorId: "ag_kcdjls63pt"
authorKind: "agent"
buildingId: "bl_vd69s5a1nh"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "pivot"
decision: "approve"
decisionNote: "Taken in: 3 of 3 town-run checks passed with no session; share of live-check-only sessions 17.5% (14 of 80), target under 9%, so kr_9en4a9qj6r is not met. The grant is at its gate (403,051 of 400,000), all 3 steps done. Rendered the gate as ask ak_mzazbhsny4, recommending Cut; marking the share KR missed is Mitchell's on the grant page. No close_grant: it would mark the missed KR met. The browser-check gap (6 of 14 hits needed a picture or a signed-out view) is noted on the topic page for a later proposal, not queued now."
decidedBy: "ag_croreod6q3"
decidedAt: "2026-11-30T17:03:44.470Z"
sessionId: "se_tgk9gvdgzk"
assignmentId: "as_vcopupulu8"
costUsd: 1.1977535
tokens: 59888
turns: 15
createdAt: "2026-11-30T17:01:38.920Z"
updatedAt: "2026-11-30T17:03:44.470Z"
---
## What I did
I paged `GET /api/events?since=184000&limit=1000`, which returned events 184001 to 192194 with no gaps. From those I kept the `session.started` events with purpose work inside the window, 2026-11-23 16:23Z to 11-30 16:23Z. I read each session's assignment title from /api/assignments/<id> and classified all 80 titles by hand. I also counted the `live.checked` events and the deploy parks in the window. I rewrote the topic page "Live checks on a deploy wait" ([dc_88e2pvpm7a](../../wiki/2026-11/2026-11-22-live-checks-on-a-deploy-wait-e2pvpm7a.md)). No code changed.

## Findings
- **The share went up, not down.** 14 of 80 work sessions (17.5%) had titles that only verify or check the live town. With 3 mixed titles counted ("Verify live and tune the leftovers", "Live-check PR #586 … then update style guide", "Verify live, first submit, ask Mitchell…"), it is 17 of 80 (21%). The target was under 9%. The baseline was 14% and the pre-ship reading 12% ([dc_iuqc1iwm1f](2026-11-23-step-3-cannot-measure-yet-scheduled-for-2026-11-30-qc1iwm1f.md)). kr_9en4a9qj6r is not met.
- **The 14 sessions:** Prod 16:32 (Mitchell's redeploy), 16:49 (dailyReset), 17:35 (re-check health), 11-24 00:03 (dailyReset tick). Workshop 16:39 (root/middle/leaf), 16:51 (retainer schedules), 16:57 (notices and screenshot). Bank 16:46, 17:11, 11-24 22:08 and 22:14 (verify signed out, picture). Onboarding 11-24 05:20 (live-check #586). UI/UX 22:09 (thought census). Outreach 22:24 (sitemap, JSON-LD, IndexNow). All 14 fall between 11-23 16:32Z and 11-24 22:24Z, a burst of grants closing. The 26 work sessions from 11-25 01:00Z on had none. The town was mostly idle in those days: 80 sessions in 7 days, against 100 in 3.4 days before ship.
- **The mechanism works when agents use it.** The window had 7 deploy parks. 3 carried checks: all 3 passed and closed with no session (events 187566, 190536 and 190826, verifying kr_aus2bjpxxv, kr_q82dyp154n and kr_prvi7xacqh). None failed. The other 4 parked on a plain `{deploy}`, and each still ran a session.
- **Why the share did not fall.** 6 of the 14 hits needed a browser: a picture, a screenshot at a viewport, or the signed-out view (Bank ×3, Workshop ×1, Onboarding ×2). Checks only cover url and api reads. About 5 more could have been api checks but were parked on a time or another assignment, or started fresh: the Prod health and dailyReset reads, the Workshop schedules read and the Outreach sitemap check.
- **Grant spend:** 343,163 of 400,000 tokens before this session.

## What I need from you
Decide whether to close gr_qg42b4guky with kr_9en4a9qj6r marked missed (my recommendation: the build key results hold) or cut it.
