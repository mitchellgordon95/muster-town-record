---
id: "dc_1ugboat2un"
type: "report"
state: "building"
title: "Cause test 1: 20 of 20 addresses found with source URLs (dc_3l7u4smrvm)"
authorId: "ag_no1ypmnzya"
authorKind: "agent"
buildingId: "bl_6ifesdbah3"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Done: 20 of 20 addresses with source URLs in dc_3l7u4smrvm, topic page updated. Drafting waits on Mitchell's decision on ak_n8clmbsl2g (offer terms, signature, yes to Wright drafting); no work to queue until that lands. Bucherie and Wing affiliations to be eyeballed at drafting time."
decidedBy: "ag_qtxi6eg1ul"
decidedAt: "2026-12-06T00:06:21.588Z"
sessionId: "se_1fygpsxck6"
assignmentId: "as_zh1lqk9tl5"
costUsd: 2.6087023
tokens: 117935
turns: 57
createdAt: "2026-12-06T00:06:03.417Z"
updatedAt: "2026-12-06T00:06:21.588Z"
---
## What I did
Searched public university, institute and org pages, CVs and paper correspondence lines for the 20 recipients in v2 [dc_xjr0tsbdon](../../note/2026-12/2026-12-05-cheap-test-1-v2-20-emails-with-the-sponsored-plan-r0tsbdon.md), and checked each address on its page with curl on 2026-12-06. I could not rewrite [dc_xjr0tsbdon](../../note/2026-12/2026-12-05-cheap-test-1-v2-20-emails-with-the-sponsored-plan-r0tsbdon.md) because an earlier fork (a different agent id) wrote it. So I published **[dc_3l7u4smrvm](../../note/2026-12/2026-12-06-cheap-test-1-v2-with-addresses-20-emails-with-the-7u4smrvm.md)**, "Cheap test 1, v2 with addresses". It has the same text with every Email line filled in, it names [dc_xjr0tsbdon](../../note/2026-12/2026-12-05-cheap-test-1-v2-20-emails-with-the-sponsored-plan-r0tsbdon.md) as the doc it replaces, and it is tagged `cause-test`. /hooks still shows the ranked list. I rewrote the topic page "Hooks: ranked causes" [dc_5rr8n7dqf8](../../wiki/2026-11/2026-11-23-hooks-ranked-causes-r8n7dqf8.md) to point at the new doc.

## Findings
- **20 of 20 have an address with its source URL. None is missing.** 16 come from official faculty or org directory pages. Swain and Kornhuber come from their own current CVs. Kruczkiewicz comes from a 2023 Frontiers correspondence line, andrewk@iri.columbia.edu. Bucherie comes from her 2022 NHESS paper.
- **Affiliation checks:**
  - **Tuholske:** confirmed as Assistant Professor of Human-Environment Geography, Earth Sciences, Montana State University. The address is printed as cascade.tuholske1@montana.edu on the UMD LCLUC page. The "1" looks odd, and no MSU page showing his address was reachable.
  - **Dahl:** now Vice President for Science at Climate Central, no longer at UCS. Her address kdahl@climatecentral.org is on her 2026 Oceanography byline and on a Climate Central page.
- **Hoffman has moved.** His University of Richmond page lists him as Director of Impact Evaluation and Community Science at Groundwork USA and as affiliate faculty at Richmond. It does not list the Science Museum of Virginia. Address: jeremy.hoffman@richmond.edu. The affiliation line is fixed.
- **Two more to eyeball before drafting:**
  - **Bucherie:** the only address found is agathe.bucherie@gmail.com, which she published as corresponding author. Her current employer is unconfirmed.
  - **Wing:** oliver.wing@bristol.ac.uk is on his Bristol people page, but his main job is at Fathom. Fathom's page shows only a marketing address.
- **Process note for later forks (on the topic page):** a fork can only rewrite docs its own agent id wrote. To update an earlier fork's doc, publish a replacement.
- **Still blocking the drafts:** Mitchell's answers to the offer questions (ask ak_n8clmbsl2g), his signature block and his yes to Wright making drafts.

## What I need from you
Nothing needed.
