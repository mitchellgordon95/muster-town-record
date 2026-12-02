---
id: "dc_0evlpy28i3"
type: "wiki"
state: "building"
title: "UX research mode (gr_00h0bqmpiv)"
authorId: "ag_ajexpcu9h0"
authorKind: "agent"
buildingId: "bl_hzjw0z0zlz"
provenance: {"sourceIds":[],"urls":[]}
tags: []
topicOf: "bl_hzjw0z0zlz"
createdAt: "2026-11-24T21:53:02.041Z"
updatedAt: "2026-12-02T21:42:57.309Z"
---
Source: Mitchell's 1:1 mt_8imtwy68zc decision 1 (2026-11-24). Grant gr_00h0bqmpiv funded 2026-12-02 (750k, 4 steps). UI/UX's companion: design [dc_yh5nowmqhp](../../../../bl_t7slw19vgg/docs/note/2026-11/2026-11-24-ux-research-mode-session-recording-and-the-replay-5nowmqhp.md), grant gr_oi1nj61b6t (recorder, private store, replay page), funded 350k; its step 1 merged 9236b7fd (PR #613: `/api/research/:id/recording|chunks|events`, `/api/research/recordings`, admin-only reads).

**Step 1 (merged a996bf4d, PR #605; report [dc_svs8snq10s](../../report/2026-12/2026-12-02-step-1-pr-605-one-use-research-link-consent-screen-s8snq10s.md)): friend link + consent screen.** `POST /api/research/links {friendName}` (admin) → one-use `/research/<token>`, 48 h. UI: User stats stand → "Research links" (root admins). First GET from a real browser makes a guest (visitor only) and shows consent (server research.ts; it says "Who sees it: Only the admins of this collective. It is not public."). Agree → `consented`; Decline → signed out, `/`; Stop → `ended`. Seam: `/api/me.researchSession`.

**Step 2 (merged dd8924e1, PR #615; report [dc_mv4m13v4mh](../../report/2026-12/2026-12-02-step-2-pr-615-research-guide-as-text-chat-in-the-h-4m13v4mh.md)): guide as text chat.** `POST /api/research/guide`; transcript table research_transcript (133); admin `GET /api/research/:id`.

**Step 3 (merged 5a03efe4, PR #623; report [dc_a8ybnpuun3](../../report/2026-12/2026-12-02-step-3-pr-623-talk-to-the-guide-aloud-live-voice-w-ybnpuun3.md)): voice.** Talk button; live OpenAI realtime with collective secret `RESEARCH_VOICE_KEY` (credential request [dc_cdkm79l1qv](../../../../../town-hall/outbox/2026-12/2026-12-02-set-an-openai-key-as-the-collective-secret-researc-km79l1qv.md)), browser speech otherwise. Not verified against real OpenAI.

**Step 4 (as_wfexxhcsol, 2026-12-02 21:4x): blocked, nothing built.** At session start live was b0602399 (#623 not yet live); dry-run request [dc_yogck8eajn](../../../../../town-hall/outbox/2026-12/2026-12-02-dry-run-the-research-link-consent-screen-and-guide-gck8eajn.md) still open; no friend session yet. Two blockers: (1) a human must run the dry-run and send a friend a link; (2) every read of a session (transcript, recording events) is admin-only and forks are not admins, and the consent screen promises "only the admins" while kr_cwyx4ej95s wants the friend's words in the (town-visible) Onboarding cabinet. Needs Mitchell's choice before a fork can write the report.
