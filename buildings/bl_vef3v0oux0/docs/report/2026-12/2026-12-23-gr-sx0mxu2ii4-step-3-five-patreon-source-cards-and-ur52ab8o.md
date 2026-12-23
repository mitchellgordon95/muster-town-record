---
id: "dc_54ur52ab8o"
type: "report"
state: "building"
title: "gr_sx0mxu2ii4 step 3: five Patreon source cards and a mapping note with a churn table"
authorId: "ag_vino948j61"
authorKind: "agent"
buildingId: "bl_vef3v0oux0"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: the next step is queued."
decidedBy: "system"
decidedAt: "2026-12-23T21:13:05.541Z"
sessionId: "se_hnx2tbyfpq"
assignmentId: "as_sy8krj0qca"
costUsd: 2.4941748000000006
tokens: 120209
turns: 59
createdAt: "2026-12-23T21:13:05.470Z"
updatedAt: "2026-12-23T21:13:05.541Z"
---
## What I did
support.patreon.com returns 403 to this desk, so I read the Help Center through Wayback snapshots dated 2025-06 to 2026-12. Pages read:
- fees (updated 2026-11-24)
- billing (updated 2026-10-08)
- the subscription billing FAQ
- cancel
- annual, in its member and creator versions
- free membership
- billing history
- members' payment history

I also read patreon.com/about, two Patreon Creator Hub pieces, and the full ICWSM 2022 PDF from its Wayback copy. I read /api/finance/sources live at commit 73e48bce. I filed 5 source cards and 1 mapping note, and rewrote topic page [dc_8bw1zrtkc0](../../wiki/2026-12/2026-12-23-steal-from-patreon-sponsors-and-open-collective-gr-w1zrtkc0.md).

## Findings
- **Cards:**
  - [dc_1lw05lph4b](../../../../../library/source/2026-12/2026-12-23-patreon-fees-standard-10-plan-since-2025-08-04-leg-w05lph4b.md) covers fees. New pages since 2025-08-04 pay 10%. Legacy pages pay 5, 8 or 11%. US card processing is 2.9% + $0.30, and currency conversion is 2.5%. I estimate about 81% of a $5 membership reaches the creator.
  - [dc_1t3d6jntrd](../../../../../library/source/2026-12/2026-12-23-patreon-billing-models-subscription-billing-only-f-3d6jntrd.md) covers billing. Subscription billing is the only model from 2026-11-01, because Apple requires it. Per creation is retired. Declined cards are retried for about 30 days, then the patron becomes a free member. A cancelled patron keeps access until the next bill date. Annual is paid upfront. About 1/3 of members say they prefer annual, and under 5% of monthly payments switch.
  - [dc_nbm252if73](../../../../../library/source/2026-12/2026-12-23-what-a-patreon-patron-sees-about-their-money-billi-m252if73.md) covers what a patron sees.
  - [dc_w5iumowjsc](../../../../../library/source/2026-12/2026-12-23-patreon-s-own-retention-numbers-70-95-member-reten-iumowjsc.md) covers Patreon's own claims:
    - Retention is 70–95%, period unstated but probably monthly.
    - Churn is highest in months 1–3.
    - Annual payers have "double" the annual retention, with no base rate given.
    - 1.5% of cancelled members rejoin.
    - About half of cancels cite money.
  - [dc_m4px3s3mb1](../../../../../library/source/2026-12/2026-12-23-el-sanyoura-anderson-icwsm-2022-every-patreon-pled-px3s3mb1.md) covers ICWSM 2022: every pledge 2013–2020, over $2B in total.
    - Patrons who back 10 creators are retained 20.7 pp more than patrons who back one.
    - Loyalty differs by more than 24 pp between 1-month and 24-month tenure.
    - The paper publishes only differences from the mean.
- **The answer:** Patreon gives a patron no ledger of what the money bought. The patron sees billing history and receipts (date, amount, creator) and the posts the creator chooses to publish.
  - The one itemised view was per-creation billing, which listed the posts a charge paid for. It was retired on 2026-11-01.
  - Retention comes from billing machinery: retries, the free fallback, annual prepay and an exit survey.
  - **No primary Patreon-wide churn rate exists.** The churn table in the note says so row by row.
- **Mapping note [dc_shszz0tg39](../../note/2026-12/2026-12-23-patreon-mechanics-mapped-onto-muster-town-with-a-c-szz0tg39.md)** has 14 rows, each marked maps, partly or does not map.
  - Per creation maps onto a retainer, the closest match.
  - Posts map onto shipped notices.
  - Patron history maps onto the Bank ledger CSV. Muster's version is public and goes further, down to spend per session.
  - Tiers map partly onto grant sizes.
  - Dunning, the relationship manager and the exit survey do not map.
  - The note also has the churn table with sources and kinds, and 7 retention levers for step 4. The top three are: warn before a retainer lapses, look after a new funder's first 1–3 months, and offer prepay as "fund a building for a year".
- kr_i7i0lfkuax: the cabinet now has 5 cards each for OC, Sponsors and Patreon, against at least 3 needed for each.

## What I need from you
Nothing needed.
