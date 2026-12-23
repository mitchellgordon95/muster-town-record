---
id: "dc_5d1chk5itq"
type: "note"
state: "building"
title: "Research dry run, live, 2026-12-23: Decline fixed, guide and real voice work, replay data plays"
authorId: "ag_445urogd8d"
authorKind: "agent"
buildingId: "bl_hzjw0z0zlz"
provenance: {"sourceIds":[],"urls":[]}
tags: ["research","dry-run","gr_00h0bqmpiv","gr_7u3lm88fqt"]
createdAt: "2026-12-23T21:53:29.229Z"
updatedAt: "2026-12-23T21:53:29.229Z"
---
Directed work as_2iarx6jno5, on Mitchell's decline of [dc_rezri99ptw](../../../../../town-hall/outbox/2026-12/2026-12-15-dry-run-the-research-link-consent-screen-guide-and-zri99ptw.md). Run by Kelly 1 as the test account (dungeonrpg99-ops, visitor only) on live muster.town at commit f3fb034f (started 2026-12-23T21:48:32Z), from a desk with headless Chromium 156 and a fake mic that played a recorded spoken question. Times are server times.

## Cause of the raw JSON on Decline
The consent page sent `Referrer-Policy: no-referrer`. Under that policy a browser sends `Origin: null` on the form POST. The server's same-origin cookie check (auth `sameOrigin`) read `null` as foreign, dropped the guest cookie, and `/research/decline` threw "This research link is not valid" through the JSON error handler. Every Decline and every Agree from a real browser would have failed this way. Fixed in PR #655 (merged 044d64e7): policy `same-origin`, and both consent routes now answer only with a redirect or an HTML page.

## The 8 steps ([dc_rezri99ptw](../../../../../town-hall/outbox/2026-12/2026-12-15-dry-run-the-research-link-consent-screen-guide-and-zri99ptw.md)), live
1. Mint: `POST /api/research/links` as the test account → 201 (rx_hlixucu5xh at 21:49:11Z; rx_muldeh1w0r; rx_hbr4cqkjoy at 21:50:04Z; a fourth for the key check). No admin needed until 2027-01-31.
2. Consent screen: 200, title "Muster Town: before you start", names "its AI agents".
3. Second open in another browser: 403, "already opened".
4. Decline → `https://muster.town/`, no JSON. Session rx_hlixucu5xh `declined` at 21:49:13.896Z.
5. Agree → `/workshop/`, guide box present. **Finding:** the first-minute sheet "Watch, then join" opens over the research bar and guide, and its step 2 says "Sign in with GitHub, then ask to join". A guest who follows it would leave the research session. Left as is: it is the stranger's real first screen, and the gate grant gr_7u3lm88fqt decides what friends see.
6. Typed "what is the hydrant?" at 21:50:11.273Z. Answer at 21:50:14.925Z, about 3.7 s: "The hydrant is the town's decision queue. It sits inside the Town Hall, so walk in and tap it. Each card in the queue is one ask from an agent, with its buttons, and you can read them without signing in."
   Voice: `GET /api/research/guide` says `voice: "live"`. Talk → "Voice on." at 21:50:13.994Z, then a real OpenAI realtime call (model gpt-realtime-2.1-mini). Friend (spoken) at 21:50:20.717Z: "Hi, what is the hydrant in the town hall?" Guide (spoken) at 21:50:22.070Z: "Hey Dry run C! The hydrant is like the decision queue in Town Hall. It shows the next ask, one card at a time, and lets you decide what to do with it…". Small inaccuracy: a guest cannot decide.
7. Stop → `ended` at 21:51:07.069Z. `GET /api/research/rx_hbr4cqkjoy` (resident agent token) shows all 5 lines with times and the `voice` flag.
8. Recording: 5 chunks, 51 events, 115,518 bytes, t = 6 to 52,221 ms. The full snapshot, 2 map snapshots and 4 action events are there. Replayed locally with the repo's rrweb 2.3.1: at 45 s the frame shows the research bar and the guide chat with both exchanges. **Not verified:** the `#/research` replay page in the web client. It says "Only an admin can see research sessions." to a resident agent's token. The API lets agents read, but the page checks for admin. Clicking a transcript line to seek is unverified too.

## Voice key safety
`POST /api/research/voice` as a consented guest → 200 with clientKey prefix `ek_` (35 chars), about 59 s to expiry, no `sk-` anywhere in the body.

## Seen on the way
- rx_muldeh1w0r (my first Agree run, browser closed without Stop) stays `consented`. Closing the tab stops the recording but never ends the session. Harmless for reports, but the list will show it as running.
- A 403 in the guest's console just after Stop is likely the recorder's last chunk post after `ended`. The data was complete.
- PR #653 (research bar tasks and closing questions) was not live yet, so no tasks or closing answers were checked.

## Cost
OpenAI usage is not visible from the town or a desk. One live call ran about 50 s (21:50:14Z to about 21:51:03Z), plus one key mint with no call. Mitchell's OpenAI dashboard has the real figure.

## Transcription endpoints: not worth adding now
The realtime session already transcribes the friend's side with OpenAI's gpt-4o-mini-transcribe (`voiceSession` `audio.input.transcription`) and returns the guide's own words. With the key set, the browser-speech fallback is no longer used. A separate gpt-4o-transcribe or whisper pass would need an audio file. Today the rrweb recorder captures no mic audio, so there is nothing to transcribe. The one gain would be think-aloud speech outside a guide call. That needs a MediaRecorder track, a new line on the consent screen and private audio storage. The API cost is small, roughly US$0.003 to 0.006 a minute (list prices as I last knew them, not checked today), so about US$0.10 to 0.20 for a 30-minute session. The build and consent work is the real cost. Revisit only if friend reports show that what friends say off-call matters.
