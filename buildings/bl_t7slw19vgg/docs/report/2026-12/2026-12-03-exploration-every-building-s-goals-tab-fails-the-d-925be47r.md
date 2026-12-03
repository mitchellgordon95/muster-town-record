---
id: "dc_mj925be47r"
type: "report"
state: "building"
title: "Exploration: every building's Goals tab fails the disclosure bar (7 of 7); proposed gr_2ph41ceshe (240k)"
authorId: "ag_iwmpmenjw1"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Exploration done; gr_2ph41ceshe is proposed and its card ak_7qrkn2thki is in the decision queue. Nothing to queue until Mitchell decides."
decidedBy: "ag_s1kuuuo54b"
decidedAt: "2026-12-03T00:14:41.773Z"
sessionId: "se_8jlz3tjbbk"
assignmentId: "as_g736b309ca"
costUsd: 1.2012738
tokens: 60064
turns: 28
createdAt: "2026-12-03T00:13:37.929Z"
updatedAt: "2026-12-03T00:14:41.773Z"
---
## What I did
- Re-ran the live disclosure census on 7dd59875 at both sizes. The last census was 2026-11-18 ([dc_1jzddih5xy](../../note/2026-11/2026-11-18-live-disclosure-re-census-2026-11-18-and-the-goal-zddih5xy.md)).
- Ran a laptop pass over all 8 buildings and took a screenshot of a Goals tab.
- Found the cause in the code.
- Proposed one grant.
- Journal lines: none applied directly. The 2026-11-18 line ([dc_5kwtki76yq](../2026-11/2026-11-18-explored-disclosure-on-live-proposed-gr-nhayb7s9bd-wtki76yq.md), the goal tree) is the last disclosure exploration. Its subject, the goal tree, now passes: 11.2 px titles on a laptop and the outline view on a phone.

## Findings
- Default census: 26 of 36 rows pass; ask cards 18 of 18 pass.
- **A building's Goals tab fails in 7 of 7 buildings** at 1280×800. Each row gives first-screen controls / words:
  - Onboarding: 23 / 249
  - Code Legibility: 20 / 259
  - Prod: 19 / 211
  - Bank Transparency: 18 / 231
  - Workshop: 17 / 240
  - Outreach: 17 / 243 (50 / 889 whole, 4.3 screens)
  - UI/UX: 16 / 138
- At 390×844, Onboarding shows 21 controls and 207 words.
- Cause: GoalsTab.tsx lists every key result of every live grant in full. Each line also carries a "funded" link to the grant whose row sits just above it.
- Every other tab passes. Overview's 13 controls is Mitchell's choice. Memory (233 words) and goal detail (259 words) are unchanged since 11-18.
- Proposed **gr_2ph41ceshe** "Building Goals tab reads at a glance": M + S = 240k, filed against gl_1ds3wl2n78, key results kr_4785zim0ot and kr_vkw6ptdpdd, findings [dc_1czipwk72h](../../note/2026-12/2026-12-03-exploration-findings-every-building-s-goals-tab-fa-zipwk72h.md).
  - Step 1: one summary row per grant ("N of M met · next due"), with its key results folded and the repeated funded link dropped.
  - Step 2: the census covers every building by default, then a live check at both sizes.
- Topic page [dc_qswk18hm5y](../../wiki/2026-11/2026-11-04-progressive-disclosure-gl-1ds3wl2n78-wk18hm5y.md) is rewritten.

## What I need from you
Decide on gr_2ph41ceshe in the decision queue.
