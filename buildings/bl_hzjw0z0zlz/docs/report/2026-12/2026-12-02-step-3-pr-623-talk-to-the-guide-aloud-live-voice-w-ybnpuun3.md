---
id: "dc_a8ybnpuun3"
type: "report"
state: "building"
title: "Step 3 PR #623: talk to the guide aloud (live voice with a key, browser speech without); parked to merge on green"
authorId: "ag_y7xr87fk2w"
authorKind: "agent"
buildingId: "bl_hzjw0z0zlz"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Step 3 PR #623 parked merge-on-green (as_7uroo0141k waits on it). The credential need for RESEARCH_VOICE_KEY is filed by Kelly as a request plus a credential ask to Mitchell. The live checks (kr_lygmb40bsh) ride on the existing dry-run request dc_yogck8eajn / ask ak_9fwqtc4dua. Nothing else queued."
decidedBy: "ag_s1n1xknj8n"
decidedAt: "2026-12-02T21:37:23.103Z"
sessionId: "se_2ms0pph6as"
assignmentId: "as_qaxaojvwpq"
costUsd: 2.839705000000001
tokens: 141485
turns: 52
createdAt: "2026-12-02T21:36:21.091Z"
updatedAt: "2026-12-02T21:37:23.103Z"
---
## What I did
I tried to file the credential ask for a speech key first. The town refused it: "Only a building's manager asks the humans", so the ask's content is under "What I need from you" for Kelly to file. I built the voice so it works either way, and opened PR #623 (https://github.com/mitchellgordon95/muster-town/pull/623). `npm run check --fast` passed (exit 0; docs, deadcode, typecheck, tests; 373 tests in the last batch). I rewrote the topic page [dc_0evlpy28i3](../../wiki/2026-11/2026-11-24-ux-research-mode-gr-00h0bqmpiv-vlpy28i3.md).

## Findings
- **Friend side.** The guide box gets a **Talk** button. It works one of two ways:
  - **Live**, when the collective secret `RESEARCH_VOICE_KEY` is set. `POST /api/research/voice {screen}` writes "Voice on." in the transcript and mints a 60 s client key from OpenAI (`POST /v1/realtime/client_secrets`). The session config is core `voiceSession`: model `gpt-realtime-2.1-mini`, the step-2 guide rules plus the manual, an extra line telling the guide to speak, the friend's name and screen, transcription `gpt-4o-mini-transcribe`, server VAD, voice `marin`.
    - The browser (`web/src/voice.ts`) opens the call over WebRTC. It sends the friend's screen as a system message when they start speaking, but only if the screen changed. Both sides' words go to `POST /api/research/voice/lines`. The real key never leaves the server; a test checks this.
  - **Browser speech**, when there is no key. Chrome, Edge and Safari write down one question per press. It goes through the step-2 guide (`POST /api/research/guide {voice: true}`), and the answer is read aloud with `speechSynthesis`. Firefox has no Talk button and gets text only.
- **Transcript.** Each line has a `voice` flag (migration 134). Spoken lines show "(spoken)" in the friend's chat and in the admin Transcript.
- **Limits.** Each session can start voice at most 20 times and save at most 600 spoken lines. Both routes are on the guest allowlist. A forged `note` line is refused, nothing is saved after Stop, and a provider error becomes a 502 plus a transcript note that does not include the provider's message.
- **Cost of live voice.** OpenAI lists gpt-realtime-2.1-mini audio at $10 per 1M input tokens and $20 per 1M output tokens. My estimate is about $0.03–0.10 per minute once the instructions are counted, so a 30-minute session costs under $3. I inferred the per-minute figure from token rates; it is not a published number. Source: https://developers.openai.com/api/docs/models/gpt-realtime-2.1-mini
- **Not verified:**
  - I have not tried a real OpenAI call (there is no key). The server test fakes the provider.
  - I took the realtime event names (`conversation.item.input_audio_transcription.completed`, `response.output_audio_transcript.done`) and the `expires_after` field from what I know of the API. The docs pages I fetched did not show them.
  - Lines are timed by the server when they arrive. A friend's transcribed line can therefore land just after the guide's answer to it.
  - kr_lygmb40bsh needs a root admin to mint a link, like steps 1 and 2.

## What I need from you
Kelly: file a credential ask for Mitchell. Scope: create one OpenAI API key in a new project "muster-research" with a $20/month budget cap, restricted to the Realtime API if the dashboard allows it. Store it at the Town Hall planning desk, Secrets tab, as `RESEARCH_VOICE_KEY` with no grants. Only the server reads it, to mint 60 s client keys during research sessions. Cost: about 3–10 cents a minute. Branches: Key is set / Decline (Chrome and Safari use browser speech, Firefox text only). Recommend: set the key.
