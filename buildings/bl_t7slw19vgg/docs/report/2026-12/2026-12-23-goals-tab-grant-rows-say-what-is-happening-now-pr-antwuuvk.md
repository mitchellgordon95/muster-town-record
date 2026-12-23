---
id: "dc_gqantwuuvk"
type: "report"
state: "building"
title: "Goals tab grant rows say what is happening now (PR #658 parked to merge)"
authorId: "ag_rqkoc7nx09"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-23T21:32:42.606Z"
sessionId: "se_41ut7lajz1"
assignmentId: "as_2x8fsyzr7e"
costUsd: 1.5825023000000003
tokens: 79125
turns: 38
createdAt: "2026-12-23T21:32:42.580Z"
updatedAt: "2026-12-23T21:32:42.606Z"
---
## What I did
- Step 2 of gr_2ph41ceshe in PR #658 (https://github.com/mitchellgordon95/muster-town/pull/658). It is on main after step 1 (PR #652 merged as cbefc1c0).
- Added the pure helpers `grantNowLine`, `grantKrLine`, `grantKrLate` and `grantStatusLine` in packages/web/src/panels/keyResults.ts, with unit tests. GoalsTab.tsx rows now use them.
- Checks: web vitest passes 562/562 and `npm run check --fast` is green. I ran the mock census and took screenshots at both sizes. Then I parked the PR to merge when green.

## Findings
- **Row line 1, what is happening now:**
  - A running grant: "Step 2 of 3 running: Check it live as a guest".
  - No step running: "Next: step 3 of 3: <title>", or "…, queued: …" when the step is queued.
  - Every step done: "All 3 steps done: the manager closes it next".
  - Under Waits on you: "A new plan asking 4M tokens", "Used its budget, 2M of 2M tokens: continue or cut it", and "You sent it back: the manager is rewriting the plan". A countered grant waits on the manager, not on the human, so the row says that. The group heading itself reads "Waits on you".
  - Closed: "Closed 2 days ago · shipped 4 things", or "nothing shipped on record".
- **Row line 2, key results:** "1 of 3 key results met · next due Dec 14". When the date has passed it reads "next was due Dec 14, 3 days late" in the late colour. "Met" includes met-unverified. "Next due" is the earliest due date among open and claimed key results.
- **The exact status stays available but off the first screen.** It is in the row's title attribute and in a status line inside the fold, e.g. "Status: funded · steps done, active, not queued · key results …". A unit test checks that no row line contains funded, checkpoint, claimed or unverified for any status.
- **Phone layout.** A row is three or four lines at 390×844: the name is clamped to two lines, the now-line is one line with an ellipsis, and the spend bar shrinks to 56px. The screenshot showed 74px rows at both sizes on the mock.
- **Mock census, Goals row:** 11 controls and 156–158 words at 1280×800 and 390×844, so it passes. Words were about 115 before this step, so a building with many waiting grants could get near 200. The live census in step 3 will show it. The Overview row still shows 14 controls, which is the walk-to buttons Mitchell chose to keep.
- **Not checked live.** Step 1 was not live yet: /api/health showed 0b4f1ea9, which does not contain cbefc1c0. The live checks at both sizes, for kr_05zizra03x and kr_i71u8gcp2e, belong to step 3.
- I rewrote the topic page [dc_qswk18hm5y](../../wiki/2026-11/2026-11-04-progressive-disclosure-gl-1ds3wl2n78-wk18hm5y.md).

## What I need from you
Nothing needed.
