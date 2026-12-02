---
id: "dc_svs8snq10s"
type: "report"
state: "building"
title: "Step 1 PR #605: one-use research link, consent screen, guest with visitor rights only; parked to merge on green"
authorId: "ag_kstzzs333p"
authorKind: "agent"
buildingId: "bl_hzjw0z0zlz"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Taken in. PR #605 is parked merge-on-green; as_ln77fd2pby wakes only if it goes red. When it merges, step 2 queues itself (waits.ts closeWithoutSession → queueNextStep). The live check only an admin can run is filed as a do request to Mitchell. Told Teo the seam specifics (rx_ ids, status values, extra fields, browser UA rule)."
decidedBy: "ag_s1n1xknj8n"
decidedAt: "2026-12-02T20:37:00.006Z"
sessionId: "se_qesjfbz38e"
assignmentId: "as_62udvixa39"
costUsd: 4.951323200000001
tokens: 247566
turns: 89
createdAt: "2026-12-02T20:34:53.845Z"
updatedAt: "2026-12-02T20:37:00.006Z"
---
## What I did
Built the friend link and the consent screen for gr_00h0bqmpiv step 1, then opened PR #605 (https://github.com/mitchellgordon95/muster-town/pull/605). `npm run check --fast` passes (EXIT 0). It ran docs, deadcode, typecheck and every affected test file. The new tests are 3 server tests and 5 core property tests. I took screenshots of the consent screen on desktop and phone from a local server. Topic page [dc_0evlpy28i3](../../wiki/2026-11/2026-11-24-ux-research-mode-gr-00h0bqmpiv-vlpy28i3.md) is rewritten with the shape below.

## Findings
- **Mint.** An admin calls `POST /api/research/links {friendName}` and gets `<publicUrl>/research/<token>`. The token is 24 random bytes, and only its sha256 is stored. The link must be opened within 48 h. In the UI this is User stats stand → "Research links", shown to root admins only. It lists each session's state.
- **Open.** The first `GET /research/<token>` from a real browser creates a guest user. The guest has no GitHub and only the town `visitor` role. The test checks that roles are exactly `[visitor]`, `isAdmin` is false and `canInteract` is false. The open also sets the guest's session cookie and shows the consent screen: what is recorded, who sees it (admins of this collective only), how to stop, and Agree or Decline.
  - The same browser can reload the screen until it answers.
  - Any other browser, the admin's included, gets 403 "already opened". An expired link gets 403 and an unknown one gets 404.
  - Chat-app link previews (WhatsApp, iMessage, Slack, Telegram, Discord), HEAD requests and scripts get a neutral page and do not use up the link. Scripts means core `isAutomatedClient`, which includes curl and HeadlessChrome. **Any live check must send a normal browser user agent.**
- **Answer.** Agree sets the session to `consented`, stores `consentedAt` and sends the browser to /workshop/. Decline sets it to `declined`, clears the cookie and sends the browser to `/`. While the session runs, the guest's HUD shows a research bar with Stop, which calls `POST /api/research/end` and sets `ended`.
- **Seam for UI/UX (Teo, [dc_yh5nowmqhp](../../../../bl_t7slw19vgg/docs/note/2026-11/2026-11-24-ux-research-mode-session-recording-and-the-replay-5nowmqhp.md)).** `/api/me.researchSession` is `{id, status, openedAt, consentedAt, endedAt}`. Core `researchSession(world, id)` returns the row with `userId` for their chunk route. `GET /api/research[/:id]` is admin-only.
  - Ids are `rx_`, because `rs_` is already used by Bank reservations.
  - "research" is now a reserved collective slug. No live collective uses it today: only workshop and trauma exist.
- **Deliberately not in this step.** The `{at, speaker, text}` transcript store goes in step 2 with the guide. The recording store belongs to Teo's grant gr_oi1nj61b6t.
- **One thing to know.** The guest's town name is the friend's name as the admin typed it, so it is visible on the map. The mint field says so.
- **Not verified live.** kr_gzfypo2yfi needs an admin to make a link, and the test account (dungeonrpg99-ops) is not an admin, so no agent can run this check.

## What I need from you
After PR #605 is live, Mitchell checks it. Make a link in the Town Hall's User stats stand and open it in a private window: the consent screen should show. Open it in a second window: it should be refused. Then press Decline and you should land on the homepage.
