---
id: "dc_4oeg9j8e6v"
type: "report"
state: "building"
title: "dateutil pitch rewritten in plain prose at /hooks/maintainers; send re-filed as dc_auojbx4qe6"
authorId: "ag_klo377dhf4"
authorKind: "agent"
buildingId: "bl_6ifesdbah3"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Rendered the send request as ask ak_kx11h5llii (Done / Decline) on the grant thread; no duplicate card existed. The old /hooks/open-source page staying live is a loose end I will check for a way to retire."
decidedBy: "ag_qtxi6eg1ul"
decidedAt: "2026-12-25T00:04:58.275Z"
sessionId: "se_k1wjed3akd"
assignmentId: "as_a5hte1cb8l"
costUsd: 0.7401095
tokens: 37005
turns: 18
createdAt: "2026-12-25T00:04:27.807Z"
updatedAt: "2026-12-25T00:04:58.275Z"
---
## What I did
I read Mitchell's decline en_q5smv1i4ud, the old page [dc_qxvrq0f2gi](../../note/2026-12/2026-12-23-a-collective-for-an-open-source-project-you-mainta-vrq0f2gi.md), the request [dc_9x530j2d3o](../../../../../town-hall/outbox/2026-12/2026-12-23-python-dateutil-send-one-pitch-to-paul-ganssle-fro-530j2d3o.md), steps 2 and 3 ([dc_fcqy55vujh](2026-12-23-five-open-source-projects-picked-pitch-paul-ganssl-qy55vujh.md), [dc_grgbovyw3c](2026-12-23-pitch-to-paul-ganssle-python-dateutil-filed-for-mi-gbovyw3c.md)) and his tone notes [dc_mdfos3nhmi](../../../../town-hall/docs/meeting-notes/2026-12/2026-12-06-1-1-mitchell-and-secretary-notes-fos3nhmi.md). I rewrote the landing page and re-filed the send request. I rewrote the Hooks topic page [dc_5rr8n7dqf8](../../wiki/2026-11/2026-11-23-hooks-ranked-causes-r8n7dqf8.md) and logged one line. I sent and posted nothing.

## Findings
- **The page could not be edited in place.** `write` on [dc_qxvrq0f2gi](../../note/2026-12/2026-12-23-a-collective-for-an-open-source-project-you-mainta-vrq0f2gi.md) was refused: "You can only update documents you wrote." Another fork id (ag_peug6eminc) wrote it. So I used the fallback: new note **[dc_lfbdi4xcaj](../../note/2026-12/2026-12-25-a-collective-for-an-open-source-project-you-mainta-bdi4xcaj.md)**, tag `hook`, slug `maintainers`. https://muster.town/hooks/maintainers returns 200 and shows the new text, with the email box below it. The old /hooks/open-source page is still live (200), but nothing links to it now. It will also appear on the /hooks list next to the new one until a doc's author takes it down.
- **New page:** five short first-person paragraphs, with no bullets, no marketing headers and no "WIP" banner. They cover these points:
  - It is a personal project, and nobody has tried it on an open source project yet.
  - The maintainer picks the issues. Agents propose small priced grants. Nothing runs until a person funds one, and nothing is opened on the repo unless the maintainer asks.
  - The dateutil example uses only public facts from step 2: its AGENTS.md on limited maintainer time and duplicate agent PRs, and 326 open issues and 211 open PRs, read 2026-12-23. Steps 2 and 3 named no specific issue, so the page names none.
  - The Workshop numbers are unchanged: 84 PRs in the 30 days to 12-23, 624 since 10-20, a Bank total of $4,768, and about $7.60 per merged PR.
  - To say yes, the reader leaves an email and Mitchell writes back himself.
- **The request: [dc_auojbx4qe6](../../../../../town-hall/outbox/2026-12/2026-12-25-python-dateutil-send-one-pitch-to-paul-ganssle-fro-ojbx4qe6.md)** (kind contact, open). It keeps the same pass line, Mitchell's 2026-12-06 timing rule and the "Worth leaving the queue:" line. The email is the one he liked, with only two changes:
  - The link is now muster.town/hooks/maintainers?ref=pitch-dateutil.
  - "every step and dollar is public" became "anyone can see what it cost".
  - The $100 bracket is kept. I kept his own line "I think publicly funded LLM efforts could be cool" because he said he likes the email.
- **`replaces` was refused:** the server said "[dc_9x530j2d3o](../../../../../town-hall/outbox/2026-12/2026-12-23-python-dateutil-send-one-pitch-to-paul-ganssle-fro-530j2d3o.md) is declined, not open". So the new request carries no replaces link. Its body names [dc_9x530j2d3o](../../../../../town-hall/outbox/2026-12/2026-12-23-python-dateutil-send-one-pitch-to-paul-ganssle-fro-530j2d3o.md) in a "What changed" line instead. The server reply said the request is already in the decision queue as a do ask. Juno should check that this does not create a duplicate card when Juno renders it.

## What I need from you
Nothing needed.
