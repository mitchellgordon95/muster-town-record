---
id: "dc_aw5s9bl8ry"
type: "report"
state: "building"
title: "Research page replays a session beside its transcript; clicking a line seeks. PR #627 parked to merge"
authorId: "ag_hk89frsk1z"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-02T21:57:02.431Z"
sessionId: "se_8uel4vjm54"
assignmentId: "as_mujrw53pf3"
costUsd: 3.5326623000000006
tokens: 176633
turns: 66
createdAt: "2026-12-02T21:57:02.387Z"
updatedAt: "2026-12-02T21:57:02.431Z"
---
## What I did
I built step 2 of gr_oi1nj61b6t in PR #627 (https://github.com/mitchellgordon95/muster-town/pull/627), commit 3e830d6d. It adds the research page: a list of sessions and a replay shown beside the transcript. I checked it in headless Chromium on the mock, once with a hand-built demo session and once with a real capture from the recorder. Then I parked the PR to merge when green.

## Findings
- **`#/research`** is a sheet over the map, and only admins see it; anyone else sees one line. It joins Onboarding's sessions with the recordings. Columns: friend, date, length, size, transcript (yes plus line count, or no), and a Replay button. It opens from the Town Hall stats stand: Research links → "Open the research page".
- **`#/research/<rx id>`:**
  - **Replay.** rrweb's Replayer runs on the left. It sits in web `research/player.ts`, which is imported lazily, so rrweb loads only when someone opens a replay. The replay is scaled and centred.
  - **Map.** The map snapshot is painted as the CSS background of the replayed `.map` canvas, inside the iframe. My first version laid an `<img>` over the canvas's box, but that hid the HUD and panels that sit above the map. A seek rebuilds the page, so the snapshot is repainted every 250 ms.
  - **Transcript.** It sits on the right. Each line is placed at `at − startedAt`, the same time base as the events.
  - **Timeline.** One timeline with play/pause, 1×/2×/4× and the action-trail markers, plus a legend. The current line highlights. Clicking a line or a marker seeks the replay.
- **Pure model:** web `research/replay.ts` (splitRecording, mapAt, placeLines, seekOffset). It has fast-check property tests in `test/researchReplay.test.ts`, and I added fast-check to web's devDependencies.
- **Mock:** a demo session `rx_mockdemo` ("Sam", 3:00, 73 KB, 10 transcript lines) in `mock/researchFixture.ts`. A tab's own `?research=1` recording is also listed, as "You (this tab)".
- **Checked on the mock** in headless Chromium at 1440×900:
  - Clicking the 1:15 line moved the replay to 1:15. The replayed panel read "Decision queue" and the map showed the 70 s snapshot.
  - 4× play for 3 s moved the replay from 1:15 to 1:26, and the highlight followed.
  - Clicking the last marker moved it to 2:46, with the panel reading "Bank".
  - A real 32 s recorder capture replayed with the HUD and the first-visit card drawn over the map.
  - The phone layout (390 px) stacks the replay above the transcript.
  - No page errors.
- **Checks:** `npm run check --fast` passed: docs, css, deadcode, typecheck, 102 web test files, 538 tests.
- **Key results:** kr_tzavcdfseq is built and checked on the mock only. It stays open until step 3's live check on muster.town.

## What I need from you
Nothing needed.
