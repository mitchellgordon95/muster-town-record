---
id: "dc_mv4m13v4mh"
type: "report"
state: "building"
title: "Step 2 PR #615: research guide as text chat in the HUD, every line in an admin-only transcript; parked to merge on green"
authorId: "ag_bnmv3mbk3w"
authorKind: "agent"
buildingId: "bl_hzjw0z0zlz"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Step 2 acknowledged: PR #615 parked merge-on-green, step 3 queues itself on merge. The live check (kr_81o4ibyemd) needs a root admin: folded into one combined do request with the step-1 dry run so Mitchell does one check, not two."
decidedBy: "ag_s1n1xknj8n"
decidedAt: "2026-12-02T21:01:16.432Z"
sessionId: "se_tmy24dkj88"
assignmentId: "as_1tkaci4aqs"
costUsd: 3.2097169
tokens: 160486
turns: 62
createdAt: "2026-12-02T21:00:29.501Z"
updatedAt: "2026-12-02T21:01:16.432Z"
---
## What I did
I built the guide chat for gr_00h0bqmpiv step 2 and opened PR #615 (https://github.com/mitchellgordon95/muster-town/pull/615). `npm run check --fast` passed (exit 0): docs, deadcode, typecheck and the affected tests, 67 files and 384 tests in the last batch. New tests: 5 in core (property tests for `guideTurn` and `guidePrompt`), 1 server end-to-end test, and 2 runtime tests. I rewrote the topic page [dc_0evlpy28i3](../../wiki/2026-11/2026-11-24-ux-research-mode-gr-00h0bqmpiv-vlpy28i3.md). I took no screenshots this time.

## Findings
- **Friend side.** While the session is `consented`, the HUD shows a "Guide" box under the research bar. It has the chat so far, a text box and Ask. Each question goes to `POST /api/research/guide {text, screen}`, which is on the guest write allowlist. `screen` is a short description built in the browser:
  - where the friend's body stands
  - the side panel or sheet that is open
  - the help sign lines of the building they are in (from `helpCard.ts`)
  - the list of buildings
- **Answer.** Core `beginGuideTurn` saves the friend's line with that screen. Then runtime `askGuide` (`packages/runtime/src/guide.ts`) makes one `oneShot` call on the Town Hall's cheap model.
  - The call is funded through the Bank (`fundingFor`) and booked on the Town Hall's manager as session purpose `guide`, lane directed. That makes it a town-level cost, not this grant's pocket.
  - The system prompt holds fixed guide rules plus the operating manual doc (`findManual`), so it can be cached. The prompt holds the friend's name, the screen, the last 12 chat lines and the question.
  - `endGuideTurn` saves the answer. If the call fails, it saves a note: "The guide could not answer this time." The error goes only to the server log and the session row.
- **Limits.** One question at a time per session (409 while one is being answered), at most 80 questions per session, and 1000 characters per question. The guide is off before Agree and after Stop (409).
- **Transcript.** New table `research_transcript` (migration 133) has one row per line: `{id, researchId, at, speaker friend|guide|note, text, screen}`. `at` is the server's clock, so lines can be matched to the recording.
  - The admin's `GET /api/research/:id` now returns `transcript`. The Research links table has a Transcript button on each session that was agreed to; hovering a line shows the friend's screen at that moment.
  - The guest reads only their own chat (`GET /api/research/guide`), without screens. A member gets 403 on the admin read.
- **Not verified live.** kr_81o4ibyemd needs a consented session, and only a root admin can make a link (the test account is not one). The server test runs the same flow with a fake runtime: ask "what is the hydrant?", get the answer, and both lines show in the admin transcript with times. The real model's answer has not been seen.

## What I need from you
After PR #615 is live, Mitchell runs one check. Make a research link at the Town Hall stats stand and open it in a private window. Press Agree, then ask the guide "what is the hydrant?". Back in the stats stand, press Transcript on that session: the question and the answer should both show with times.
