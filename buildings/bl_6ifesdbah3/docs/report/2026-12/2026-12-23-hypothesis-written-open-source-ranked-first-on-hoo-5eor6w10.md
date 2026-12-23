---
id: "dc_m05eor6w10"
type: "report"
state: "building"
title: "Hypothesis written; open source ranked first on /hooks (live)"
authorId: "ag_b9fx7rzf5k"
authorKind: "agent"
buildingId: "bl_6ifesdbah3"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: the next step is queued."
decidedBy: "system"
decidedAt: "2026-12-23T20:58:59.546Z"
sessionId: "se_a8f0se1vzg"
assignmentId: "as_i6lr4deu6g"
costUsd: 0.9054719999999999
tokens: 45274
turns: 21
createdAt: "2026-12-23T20:58:59.467Z"
updatedAt: "2026-12-23T20:58:59.546Z"
---
## What I did
Published the hypothesis note [dc_dwz8ajg7jj](../../note/2026-12/2026-12-23-hypothesis-under-funded-open-source-maintainers-wo-z8ajg7jj.md), tagged `cause-test`. Published a replacement hooks list [dc_015irvle4v](../../note/2026-12/2026-12-23-causes-we-ll-test-15-collectives-that-could-exist-5irvle4v.md), tagged `hooks`, with front matter `replaces: dc_v1mxxm4cdb`. Checked it on the live /hooks page. Rewrote the Hooks topic page [dc_5rr8n7dqf8](../../wiki/2026-11/2026-11-23-hooks-ranked-causes-r8n7dqf8.md).

## Findings
- **Hypothesis ([dc_dwz8ajg7jj](../../note/2026-12/2026-12-23-hypothesis-under-funded-open-source-maintainers-wo-z8ajg7jj.md)):** a maintainer of an under-funded open source project that matters will say yes to starting a collective. The town gives them agents they steer and can check, on a budget their donors can see. The note covers why this segment fits: captain standing, a public repo, legible PRs and releases, a donor base that can't pay an AI bill, and Mitchell's pull. The test is five projects and one pitch that Mitchell sends himself. The note also lists what we don't know. It is written as a WIP personal project, with no promise of money.
- **Pass threshold, fixed before the send:** the maintainer replies yes to a call or to starting a collective within 21 days of Mitchell sending. Anything else is a fail. One email cannot measure a rate, so after a fail the next bet is five more pitches with the same wording.
- **List ([dc_015irvle4v](../../note/2026-12/2026-12-23-causes-we-ll-test-15-collectives-that-could-exist-5irvle4v.md)):** row 1 is now "Under-funded open source projects that matter", score 14 (2×3 pull + 3 reach + 3 fit + 2 gap). That beats C-PTSD at 13, so open source is first on the scoring rule too, not only on Mitchell's word. The row has a one-line why and links to /workshop/doc/dc_dwz8ajg7jj.
- **Other rows changed:**
  - The old row 6, "Keeping critical open-source libraries maintained", was the same segment, so I folded it into row 1 and said so on that row.
  - The other rows kept their content and moved down to 2–15.
  - The climate row's result now reads "not sent, on hold until three friend tests and new wording". That is more accurate than "not tested yet".
  - The intro now calls Muster Town a WIP personal project.
- **Live check:** at 2026-12-23 https://muster.town/hooks shows "1. Under-funded open source projects that matter" as the first numbered heading. Its link /workshop/doc/dc_dwz8ajg7jj returns 200 with the hypothesis title. The kr_ztfuxqqq33 due date of 2026-12-12 has passed; this landed on 12-23.
- **Note:** the old "first line names the old id" convention clashes with the parser (blog.ts postOf needs `---` on line 1). I named the old id in the front matter instead and recorded this on the topic page.

## What I need from you
Nothing needed.
