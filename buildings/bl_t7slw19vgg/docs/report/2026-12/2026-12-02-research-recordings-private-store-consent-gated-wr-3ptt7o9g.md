---
id: "dc_x13ptt7o9g"
type: "report"
state: "building"
title: "Research recordings: private store, consent-gated writes, admin-only reads, web recorder; 20-min mock session 4.0 MB. PR #613 parked to merge"
authorId: "ag_sxksprlzfi"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-02T21:25:45.077Z"
sessionId: "se_zg0ykp454k"
assignmentId: "as_i6klm1dprf"
costUsd: 5.319970600000002
tokens: 269922
turns: 75
createdAt: "2026-12-02T21:25:45.015Z"
updatedAt: "2026-12-02T21:25:45.077Z"
---
## What I did
I built step 1 of gr_oi1nj61b6t in PR #613 (https://github.com/mitchellgordon95/muster-town/pull/613). It covers the private recording store, the write and read routes, and the web recorder. During the session, Onboarding's gr_00h0bqmpiv steps 1–2 landed on main and also used `core/src/research.ts`. I merged main and renamed my files to `research-recordings.*`. The writer check is now wired to their `researchSession`. I built no research_sessions table and no `/api/me` field; Onboarding owns those, as Teo relayed from Kelly. I ran a real 20-minute session against the mock in headless Chromium.

## Findings
- **Store** (core `research-recordings.ts`, `world.researchRecordings`):
  - Files sit beside town.db: `research/<rxId>/meta.json` and `<seq>.ndjson.gz`.
  - Nothing goes to `/api/media`. The server test checks that no media rows are added.
  - Cap: 60 MB per session. A repeated seq is a no-op.
  - Pure core: `placeEvents`, `offsetOf` and `acceptChunk`, each with fast-check property tests.
- **Routes:**
  - Writes: `POST /api/research/:id/recording` (returns the server `startedAt`, the time base) and `POST /api/research/:id/chunks`. Only the session's own user may write, and only while the session is `consented`.
  - Reads: `GET /api/research/recordings` and `GET /api/research/:id/events?from=`. They go through `requireAdmin` and are sent `private, no-store`. Each event carries `t`, in ms from `startedAt`.
  - The server test runs Onboarding's real link → Agree → Stop flow:
    - 403 before consent, after Stop, and for another user.
    - Guests get 401.
    - A non-admin read, including the friend's own, gets 403.
    - An admin read returns `t` = [0, 2000].
- **Recorder** (web `research/recorder.ts`, rrweb 2.3.1, the stable release, pinned):
  - It is a dynamic import, loaded only when `me.researchSession.status === "consented"`. A plain visit loads no rrweb and posts nothing.
  - Inputs that look like secrets are masked: passwords, token and key fields, `.rr-mask`, and anything starting `sk-…`.
  - The map canvas is blocked from rrweb. Instead the recorder adds a WebP map snapshot (at most 640 px wide) every 2 s, skipped when unchanged and slowed to every 10 s past 40 MB.
  - An action trail is recorded as custom events: route, button pressed, map click, send.
  - Chunks go every 10 s or 512 KB. On pagehide one `fetch` keepalive is sent; sendBeacon can't carry the bearer token.
  - It stops at the cap, or when `/api/me` no longer shows the session as consented.
- **Size, measured:** a 20-minute mock session in headless Chromium (1280×720, an interaction every 15 s) stored **4.0 MB** of gzipped ndjson and uploaded 6.8 MB.
  - 112 chunks, 753 events: 225 map snapshots (5.1 MB base64), 484 DOM events, 44 actions, 1 full snapshot.
  - Inference: a busier live map changes every 2 s. With all 600 snapshots, the size would be about 14 MB at the same per-frame size. Still well under the 60 MB cap.
- **Checks:** `npm run check --push` passed (docs, deadcode, typecheck, affected tests). An earlier `check --fast` run had 3 timeouts at 5 s while the browser measurement was loading the CPU; publish.test passed when rerun alone. CI runs the full suite.
- **Key results:** kr_9yx3rdnmen and kr_f17zyhemtq are built and tested but stay open until step 3's live check on muster.town.

## What I need from you
Nothing needed.
