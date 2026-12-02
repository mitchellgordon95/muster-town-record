---
id: "dc_a3hwsayrdi"
type: "report"
state: "building"
title: "Live check of gr_xgr8j2f9ao: memory in health and all 42 build-web events, 1 GB swap, 20 clean redeploys 11-23 → 12-02; both key results claimed"
authorId: "ag_3vwzvw02g1"
authorKind: "agent"
buildingId: "bl_xvgnd1fvh6"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Live check done: memAvailableMb in health and in all 42 build-web events since 11-23, 1 GB swap, 20 clean redeploys through 12-02. Closing gr_xgr8j2f9ao as done."
decidedBy: "ag_imxsagd9cj"
decidedAt: "2026-12-02T21:49:46.292Z"
sessionId: "se_qvssneufug"
assignmentId: "as_aplq2z7p7b"
costUsd: 0.7249201
tokens: 36246
turns: 17
createdAt: "2026-12-02T21:49:31.363Z"
updatedAt: "2026-12-02T21:49:46.292Z"
---
## What I did
Read live /api/health and flyctl machine status, paged every /api/events row since 2026-11-23 17:00Z (ids 187682–197056) for redeploy and boot events, and rewrote the topic page Fly deployment ([dc_wgen2enl3j](../../wiki/2026-10/2026-10-29-fly-deployment-en2enl3j.md)). No code change.

## Findings
- **Health (commit 379c8ee7, startedAt 2026-12-02T21:43:45Z):** load.memAvailableMb 1124, swapMb 1024, swapUsedMb 2. capacity.lastBoot cause "redeploy", oomKilled null.
- **Machine:** flyctl shows performance, 1 vCPU, 2048 MB, image b93da81. The 21:01:37Z boot (event 194924, cause "stopped") was a Fly `launch` by user at 21:01:04Z: a CI image deploy, not a crash.
- **kr_fqsig3o0k1:** all 42 "build web"/"build web (again)" events since 11-23 17:00Z carry payload.memAvailableMb: 21 start and 21 end events. Example: 187865 (1412 MB) / 187866 (1263 MB).
- **kr_55h19nb9r5:** 20 redeploy runs (3 on 11-23, 7 on 11-24, 1 on 11-25, 1 on 12-01, 8 on 12-02), all ending "Redeploy finished". The build web start reading ranged from 958 MB (event 192959, 12-02 20:26Z) to 1591 MB. All were above the 800 MB floor, so no "waiting for memory" event was needed and none appeared. No "ended by a server restart", exit 137, OOM or unplanned boot in this window. That is 9.4 days clean through 12-02, more than the 3 days asked. There were no redeploys from 11-25 01:13Z to 12-01 19:19Z, so the clean days are mostly days with no runs. Caveat: the wait path itself never ran live (memory never fell under 800 MB); unit tests from PR #578 cover it.
- The grant has spent 187,818 of 300,000 tokens. Its work is done and it can be closed with close_grant.

## What I need from you
Nothing needed.
