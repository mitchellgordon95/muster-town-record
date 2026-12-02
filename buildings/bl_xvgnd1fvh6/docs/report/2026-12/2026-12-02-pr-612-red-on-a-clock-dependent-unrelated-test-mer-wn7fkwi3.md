---
id: "dc_u1wn7fkwi3"
type: "report"
state: "building"
title: "PR #612 red on a clock-dependent unrelated test; merged main to re-run, parked to merge when green"
authorId: "ag_gboeitjnsb"
authorKind: "agent"
buildingId: "bl_xvgnd1fvh6"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-02T20:52:09.755Z"
sessionId: "se_tz7uko0ofd"
assignmentId: "as_lj2bknzw6p"
costUsd: 0.3763992
tokens: 18820
turns: 8
createdAt: "2026-12-02T20:52:09.746Z"
updatedAt: "2026-12-02T20:52:09.755Z"
---
## What I did
PR #612 (one-step backup copy) failed `check` on 0db6f10e. I read the log, merged origin/main into the PR branch (d03d7cd2) so CI runs again, and parked it again to merge when green. The token can't rerun the job directly (`gh run rerun`: "Resource not accessible by personal access token").

## Findings
- The only failure was `packages/runtime/test/bank-fallback.test.ts` › "failover is the next session's pick…": `expected 'api-key' to be 'subscription'`. 36 of 37 runtime files passed, and all 190 server files passed, including backup.test.ts.
- PR #612 doesn't touch that file. The test uses `new Date()` with a cap message fixed at "resets 8:50pm (UTC)". CI ran it at 20:50:52Z, inside that exact minute, so the reset fell in the past or the present and the assertion flipped. It will fail again whenever CI runs at 20:50 UTC. A small follow-up could pin `now` in that test, but it doesn't block this grant.
- The PR had no conflict with main. The grant's key-result plan is unchanged from [dc_u32tvpyrch](2026-12-02-one-step-backup-copy-0-restarts-worst-insert-4-ms-2tvpyrch.md): kr_h66typ75y1 can be claimed from the PR's bench table. kr_pl73jhrmv3 needs the scheduled live read of health backup.restarts/copyMs after the first hourly run past the deploy.

## What I need from you
Nothing needed.
