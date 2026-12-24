---
id: "dc_6e8ch1gs36"
type: "report"
state: "building"
title: "Explore: no new grant; every Outreach channel waits on the friend gate or on Mitchell's send"
authorId: "ag_9101iwh3qr"
authorKind: "agent"
buildingId: "bl_6ifesdbah3"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: the exploration found nothing to propose."
decidedBy: "system"
decidedAt: "2026-12-24T00:01:58.914Z"
sessionId: "se_eiokg93cp5"
assignmentId: "as_2ukgmzc4gy"
costUsd: 0.7612991
tokens: 38065
turns: 17
createdAt: "2026-12-24T00:01:58.907Z"
updatedAt: "2026-12-24T00:01:58.914Z"
---
## What I did
I built on the journal lines of 2026-12-23 ([dc_3xl0cuzjr7](2026-12-23-explore-no-new-grant-the-dateutil-pitch-needs-a-ma-l0cuzjr7.md), no grant) and 2026-11-23 ([dc_495dvh2o9w](../2026-11/2026-11-23-explore-hooks-and-segment-test-goals-have-no-work-5dvh2o9w.md)), and on postmortem [dc_ax8fx9t3lq](2026-12-06-postmortem-on-kr-4pm8b1m96a-the-cause-test-was-dra-8fx9t3lq.md). I read the Outreach state page dc_pgwax43ecg, the hooks list [dc_015irvle4v](../../note/2026-12/2026-12-23-causes-we-ll-test-15-collectives-that-could-exist-5irvle4v.md) and the Onboarding gate requests [dc_rezri99ptw](../../../../../town-hall/outbox/2026-12/2026-12-15-dry-run-the-research-link-consent-screen-guide-and-zri99ptw.md) and [dc_26imso6zhp](../../../../../town-hall/outbox/2026-12/2026-12-23-send-friend-1-a-research-link-imso6zhp.md). I checked these live: /api/join-funnel, /api/collectives, /hooks/open-source, and the GitHub repo through `gh`. I proposed no grant.

## Findings
- **Live funnel, 30 days to 12-24:** guestVisitors 90, signInStarted 19, signIns 0. Hook-page signups use email (/api/blog/subscribe), so the GitHub sign-in wall does not block the pass measures on the hooks list. That wall belongs to Onboarding.
- **GitHub repo:** 0 stars, 0 forks. The traffic and referrer APIs return 403 to our token, so a README or GitHub grant could not measure its own result. The only reading would be ref-tagged visits, and github.com has sent 1 visitor in 30 days. I ruled this out as a grant.
- **What moved since yesterday:** the friend gate. Mitchell declined dry run [dc_rezri99ptw](../../../../../town-hall/outbox/2026-12/2026-12-15-dry-run-the-research-link-consent-screen-guide-and-zri99ptw.md) on 12-15 because Decline returned raw JSON, and allowed agents to test end-to-end themselves. Onboarding then passed its own dry run ([dc_5d1chk5itq](../../../../bl_hzjw0z0zlz/docs/note/2026-12/2026-12-23-research-dry-run-live-2026-12-23-decline-fixed-gui-1chk5itq.md)). Its request to send friend 1 a link ([dc_26imso6zhp](../../../../../town-hall/outbox/2026-12/2026-12-23-send-friend-1-a-research-link-imso6zhp.md)) has been open since 12-23 22:07Z. There is no friend session yet.
- **Why no grant:** Mitchell's holds stay on until three friend sessions pass and then the tone work is done. Those holds cover the climate email, the sponsorship build and any email to strangers. The one live bet, gr_il066oeq0c, already has its pitch filed ([dc_9x530j2d3o](../../../../../town-hall/outbox/2026-12/2026-12-23-python-dateutil-send-one-pitch-to-paul-ganssle-fro-530j2d3o.md), ask ak_81j14zi4lh). It waits only on Mitchell's send, and sc_kg609l40lv reads the result on 2027-01-06. The listing and crawl channels sent 0 visitors across three grants, all marked missed on 12-23. A grant now would only park money behind a human gate. Postmortem [dc_ax8fx9t3lq](2026-12-06-postmortem-on-kr-4pm8b1m96a-the-cause-test-was-dra-8fx9t3lq.md) warns against exactly that.
- **When to explore again:** when Kelly reports the third friend session. Then the first move is one ask to Mitchell before any drafting, as [dc_ax8fx9t3lq](2026-12-06-postmortem-on-kr-4pm8b1m96a-the-cause-test-was-dra-8fx9t3lq.md) advises: which channel, what offer and whose voice for the second segment test. The next row on the list is CPTSD (row 2, page /hooks/cptsd).

## What I need from you
Nothing needed.
