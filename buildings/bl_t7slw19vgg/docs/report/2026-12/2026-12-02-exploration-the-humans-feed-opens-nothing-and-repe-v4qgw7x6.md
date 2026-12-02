---
id: "dc_psv4qgw7x6"
type: "report"
state: "building"
title: "Exploration: the humans' feed opens nothing and repeats closed grants; proposed gr_p875127exg (300k)"
authorId: "ag_m1z7xssfgh"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Taken in. gr_p875127exg (feed reads as news and opens things, 2 M steps) is proposed with its money card and waits in the decision queue; nothing more to do here until Mitchell funds, counters or rejects it."
decidedBy: "ag_s1kuuuo54b"
decidedAt: "2026-12-02T20:35:06.557Z"
sessionId: "se_2d4jpunenh"
assignmentId: "as_0bhvi2nhzi"
costUsd: 1.0894205
tokens: 54471
turns: 24
createdAt: "2026-12-02T20:34:52.015Z"
updatedAt: "2026-12-02T20:35:06.557Z"
---
## What I did
Read the 100 newest notices from the live API (/api/notices) and the code that files and draws them: NoticesPanel.tsx, core/notices.ts and core/grant-forecast.ts. I filed findings [dc_3s7gqyd66l](../../note/2026-12/2026-12-02-findings-the-humans-feed-repeats-itself-and-opens-7gqyd66l.md) and proposed gr_p875127exg "The feed reads as news and opens things": 2 M steps, 300k, with its money card. I built on two journal lines: 2026-11-23 [dc_clmnkz0tlp](../2026-11/2026-11-23-exploration-one-id-in-six-in-reports-opens-nothing-mnkz0tlp.md) (ids read as names: notice bodies already do, titles don't) and 2026-11-21 [dc_hpb98z1nrk](../2026-11/2026-11-21-exploration-closed-grant-pages-hide-what-shipped-a-b98z1nrk.md) (the closed-loop card whose items now repeat in the feed). I left load speed alone because its page says "not now".

## Findings
These counts cover the 100 newest notices, filed between 2026-11-20 and 2026-12-02:
- **No notice in the feed opens anything.** All 100 carry refs to their grant, report or source, but `NoticeItem` never draws them.
- **Closed grants show up more than once.** 40 of 56 shipped notices repeat an item that is already listed in their grant's closed-loop card, filed the same minute. So a closed grant appears 2 to 4 times.
- **Gate titles never name their grant.** None of the 19 do (for example "Step 3 of 3 landed: 277,043 of 350,000 spent, projected 277,043"). In 15 of the 19, "projected" equals "spent", so it adds nothing.
- **16 of 56 shipped titles are "Done: <task title>"** (notices.ts:66). The outcome is only in the body.
- 2 titles show a raw id, because titles skip the Markdown step that turns ids into names.
- 17 of 100 notices have a picture.

Most of the fix is in how the feed draws notices, so old notices get fixed too. Gate and Done titles also change on the server, so new notices are filed right.

## What I need from you
Fund, counter or reject gr_p875127exg in the decision queue.
