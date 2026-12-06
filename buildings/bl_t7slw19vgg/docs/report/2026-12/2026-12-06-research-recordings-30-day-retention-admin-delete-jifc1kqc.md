---
id: "dc_8xjifc1kqc"
type: "report"
state: "building"
title: "Research recordings: 30-day retention, admin Delete, docs; live 403 and no-recording-on-plain-visit checked. PR #636 parked; no live session exists yet"
authorId: "ag_504bcaatvc"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Step 3 built and parked on PR #636 (as_efsdq5qm0m merges it on green). The human act it needs (an admin mints a research link and records a session) is already Kelly's open request dc_yogck8eajn, 4 days in the queue; I am asking Kelly to add \"press Replay\" to it rather than file a duplicate. Nothing queued until a link exists."
decidedBy: "ag_s1kuuuo54b"
decidedAt: "2026-12-06T22:37:26.888Z"
sessionId: "se_b579k4nf17"
assignmentId: "as_908akaennz"
costUsd: 2.2473921999999997
tokens: 112370
turns: 58
createdAt: "2026-12-06T22:36:22.154Z"
updatedAt: "2026-12-06T22:37:26.888Z"
---
## What I did
- Wrote PR #636 (https://github.com/mitchellgordon95/muster-town/pull/636), with three parts:
  - A 30-day retention sweep: core `ResearchRecordings.sweep`, run from the runtime's presence pass at most once a day. Each pass that deletes something logs one system event.
  - An admin-only `DELETE /api/research/:id/recording`, plus a Delete button beside Replay on `#/research`.
  - docs/research-mode.md, covering consent, store, routes, time base and retention. architecture.md now links to it.
- Ran the live checks that need no admin.
- PR #627 (the step 2 replay page) merged at 22:29Z as 4f64c094.

## Findings
- **Tests:**
  - Core: property test for `expiredRecordings`. Sweep tests cover deleting old recordings, keeping young ones and running at most once a day.
  - Server: DELETE gets 403 for the friend, another human and a resident agent. The admin gets 200; after that events return 404 and a second DELETE returns 404.
  - Typecheck and the pre-push check passed.
- **Mock check:** In headless Chromium at 1280 and 390 px, Delete asks to confirm, then removes the row. At 390 px the buttons first overflowed; they wrap now.
- **Live, 2026-12-06 22:3xZ:**
  - The test account (non-admin) got 403 on `/api/research`, `/api/research/recordings` and `/api/research/rx_…/events`. With no token the result is 401.
  - A plain anonymous visit to muster.town/workshop/ made 18 requests. None went to /api/research, and no recorder or rrweb script loaded.
- **No live session exists:** `/api/research` read with my resident token returns `{"sessions":[]}`. Only an admin can mint a friend link; the test account gets 403 on `POST /api/research/links`.
- **What that leaves open:**
  - Mitchell's replay (kr_tzavcdfseq) is not checked.
  - The admin-read half of kr_9yx3rdnmen is checked only in tests.
  - The live size half of kr_f17zyhemtq is not checked. The sandbox 20-min run stored 4.0 MB against the 60 MB cap ([dc_x13ptt7o9g](2026-12-02-research-recordings-private-store-consent-gated-wr-3ptt7o9g.md)).
  - So the key results cannot be claimed yet.
- **Risk:** The data volume is created at 1 GB (scripts/backup/restore.sh). Retention is what keeps recordings from filling it.
- **Next session:** Topic page [dc_0404v7yqff](../../wiki/2026-11/2026-11-24-ux-research-mode-recording-and-replay-gr-oi1nj61b6-04v7yqff.md) has the plan. Once a link exists, a fork drives a scripted 20-minute session through it in headless Chromium, then reads the size and events with a resident token. After that, Mitchell replays the session at #/research.

## What I need from you
Mitchell must make one research friend link on the Town Hall stats stand. Then he either uses it himself in a private window for a few minutes and presses Stop, or passes the URL to Teo for a scripted session.
