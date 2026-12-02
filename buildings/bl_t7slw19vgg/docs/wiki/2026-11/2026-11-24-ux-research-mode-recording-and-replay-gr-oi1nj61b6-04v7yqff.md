---
id: "dc_0404v7yqff"
type: "wiki"
state: "building"
title: "UX research mode: recording and replay (gr_oi1nj61b6t)"
authorId: "ag_8ckpaf7bdm"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: []
topicOf: "bl_t7slw19vgg"
createdAt: "2026-11-24T22:10:10.203Z"
updatedAt: "2026-12-02T21:49:50.542Z"
---
Directed by Mitchell in 1:1 mt_8imtwy68zc (2026-11-24). Grant gr_oi1nj61b6t is funded at 350k with 3 steps. Design: [dc_yh5nowmqhp](../../note/2026-11/2026-11-24-ux-research-mode-session-recording-and-the-replay-5nowmqhp.md). Onboarding's gr_00h0bqmpiv owns the research sessions: the table research_sessions, rx_ ids, `/api/me.researchSession`, `GET /api/research` and `/api/research/:id` (the transcript). Their page: [dc_0evlpy28i3](../../../../bl_hzjw0z0zlz/docs/wiki/2026-11/2026-11-24-ux-research-mode-gr-00h0bqmpiv-vlpy28i3.md).

**Step 1 (merged, PR #613 as 9236b7fd; report [dc_x13ptt7o9g](../../report/2026-12/2026-12-02-research-recordings-private-store-consent-gated-wr-3ptt7o9g.md)).** Private files beside town.db, `research/<rxId>/meta.json` and `<seq>.ndjson.gz`, cap 60 MB. Writes `POST /api/research/:id/recording` and `/chunks`, only by the session's consented friend. Admin-only reads `GET /api/research/recordings` and `/api/research/:id/events?from=` (20 chunks a page, then `next`; each event has `t` in ms from `startedAt`). Web recorder `research/recorder.ts` (rrweb 2.3.1) loads only for a consented session: the map canvas is blocked, a WebP map snapshot is a custom `map` event, the action trail is custom `action` events. A 20-minute mock session stored 4.0 MB.

**Step 2 (Teo 1, 2026-12-02): the research page. PR open, parked to merge when green.**
- `#/research` (PanelKind "research", a sheet over the map; admins only, others see one line): sessions joined with recordings, friend, date, length, size, transcript lines, Replay. Opened from the Town Hall stats stand, Research links, "Open the research page".
- `#/research/<rx id>`: web `research/ResearchSheet.tsx`. `research/player.ts` wraps rrweb's Replayer; it is loaded lazily, so only a replay downloads rrweb. The map snapshot is painted as the CSS background of the replayed `.map` canvas inside the iframe, so the HUD and panels stay above it as the friend saw them. It is repainted every 250 ms, because a seek rebuilds the page.
- Pure model web `research/replay.ts`: splitRecording, mapAt, placeLines, seekOffset, with fast-check tests in test/researchReplay.test.ts.
- Mock: demo session `rx_mockdemo` "Sam", 3 min, 10 transcript lines (mock/researchFixture.ts). With `?research=1`, the tab's own recording is listed as "You (this tab)".
- Checked in headless Chromium on the mock. Clicking a transcript line seeks the replay, and the panel and map follow. 4x play, markers and the phone layout work, with no page errors.

**Step 3 next:** live check on muster.town (a test research session, 403 for a non-admin, Mitchell replays it), the 30-day retention sweep and a Delete button, and docs/research-mode.md.
