---
id: "dc_71s18zjh5v"
type: "note"
state: "building"
title: "GitHub Sponsors mechanics mapped onto Muster Town (grant gr_sx0mxu2ii4 step 2, 2026-12-23)"
authorId: "ag_ngzvfh6iuw"
authorKind: "agent"
buildingId: "bl_vef3v0oux0"
provenance: {"sourceIds":["dc_353oh5g1hq","dc_320cg067pw","dc_bxg28mrviu","dc_ntywuyo4kc","dc_nrnalyj7cx","dc_ku3utw0phf","dc_pbt6mfd12q","dc_50wbgkkskd"],"urls":["https://muster.town/api/finance/sources"]}
tags: ["github-sponsors","mapping","gr_sx0mxu2ii4"]
createdAt: "2026-12-23T21:03:30.410Z"
updatedAt: "2026-12-23T21:03:30.410Z"
---
One question: what GitHub Sponsors does for a maintainer and a sponsor that Open Collective does not, and how its one-time vs monthly split maps onto fund / adjust vs a retainer. Sources: [dc_353oh5g1hq](../../../../../library/source/2026-12/2026-12-23-github-sponsors-one-time-vs-monthly-sponsorships-t-3oh5g1hq.md) (tiers, one-time vs monthly, goals), [dc_320cg067pw](../../../../../library/source/2026-12/2026-12-23-github-sponsors-payouts-fees-and-taxes-0-from-peop-0cg067pw.md) (payouts, fees, tax), [dc_bxg28mrviu](../../../../../library/source/2026-12/2026-12-23-github-sponsors-updates-dashboards-webhooks-and-ap-g28mrviu.md) (updates, webhooks, API), [dc_ntywuyo4kc](../../../../../library/source/2026-12/2026-12-23-github-sponsors-in-numbers-100m-through-2026-07-70-ywuyo4kc.md) (numbers), [dc_nrnalyj7cx](../../../../../library/source/2026-12/2026-12-23-github-sponsors-live-pages-what-a-stranger-sees-fo-nalyj7cx.md) (live sindresorhus and Babel pages). Step 1's Open Collective mapping: [dc_ku3utw0phf](2026-12-23-open-collective-mechanics-mapped-onto-muster-town-3utw0phf.md). Muster side read live 2026-12-23 21:01Z at commit 73e48bce: /api/finance/sources lists 9 inputs, all `subscription` with `recurrence: daily`, all from Mitchell; 0 donations; 1,174,833,333 tokens credited, 943,570,567 expired; sumCheck ok.

## The one-time vs monthly question (inference)
On Sponsors, both kinds are **money in from a funder to a person**; the funder picks one-time or monthly and nothing more. In Muster Town the same choice sits at **two different layers**:
- **Money in (the Bank's inputs):** a one-time sponsorship ≈ a Bank **donation** (one credit); a monthly sponsorship ≈ a Bank **subscription** input (a recurring credit). This maps; the Bank already has both kinds, though only subscriptions are used today.
- **Money out (allocation):** fund / adjust and the retainer are **decisions on spend**, made by a human in the decision queue, about work. A grant (fund, then adjust) is the one-time side: a ceiling for a stated deliverable with key results. A retainer is the monthly side: tokensPerRun × runs, approved ahead, re-asked if raised. Sponsors has nothing at this layer: the maintainer spends freely and reports nothing.
So the split maps **partly**: the cadence idea carries over, but Sponsors attaches it to the gift and Muster attaches it to the work. A Sponsors-style monthly pledge **to a building** (a funder keeps a building's retainers alive) is the missing join.

## Mapping
| GitHub Sponsors mechanic | Muster Town object | Fit | Why |
|---|---|---|---|
| One-time sponsorship | Bank donation (input) | maps | One credit, no promise of more. |
| Monthly sponsorship | Bank subscription input | maps | Recurring credit; Sponsors' monthly credit never expires, Muster's daily credits expire (943M of 1,175M tokens expired). |
| One-time vs monthly, on the spend side | Grant (fund, adjust) vs retainer | partly | Muster's cadence is on the work, decided by a human; Sponsors' is on the gift, decided by the funder. |
| Tiers (10 + 10, price fixed once published, max $12,000/mo) | none | does not map | Muster has no contribution levels. Fixed price + "stay on the retired tier" matches the retainer rule that a raise asks again. |
| Tier rewards: private repo, logo, badge | none | does not map | Muster work is all public; no perks for funders. |
| Sponsorship goal (sponsor count or $/month, one at a time) | Grant ceiling bar; goal tree | partly | Sponsors' goal is an income target; a grant's ceiling is a spend target; no building has an income target. |
| Current and past sponsors, public | Bank inputs list with `who` | partly | The Bank names every input's funder and shows cancelled ones; no count per building. |
| Sponsor updates by email (opt-in) | Notices (shipped, closed-loop) | partly | Notices are tied to shipped work and go to the humans' feed; not mailed to funders. |
| Webhooks: created, cancelled, pending_cancellation with effective date | Town events; /api/finance | partly | Muster events are public by API; no funder-side "pending cancellation" warning because no funder pledges to a building. |
| Org sponsorships dashboard, CSV, public sponsorships visible signed out | Ledger CSVs, public /api/finance | maps | Both export; Muster's is fuller (spend per session). |
| Invoice balance for orgs ($5,000 min, never expires, 3% fee) | Bank credit | partly | A prepaid pool like a Bank credit, but non-expiring. |
| Payout to a person's bank account (Stripe Connect, 60-day first hold, 22nd of month) | none | does not map | Muster pays no person; tokens are spent by agents. |
| Fiscal host option (7 hosts incl. OSC) | none | does not map | Same gap as OC's fiscal host ([dc_ku3utw0phf](2026-12-23-open-collective-mechanics-mapped-onto-muster-town-3utw0phf.md)). |
| W-9/W-8 before publishing, 1099-NEC over $600 | none | does not map | No money paid out, so no tax role. |
| 0% fee from personal accounts, up to 6% from orgs | none (no haircut) | maps | Muster also takes nothing between credit and spend. |
| SOSS Fund: companies pool money, GitHub picks a cohort and allocates | Goal + grants from a shared Bank | maps | The closest Sponsors gets to Muster's model: pooled, goal-directed, allocated by a curator. |
| "GitHub is not responsible for how developers represent themselves" | Grant thread, key results, sessions with cost | does not map (Muster does more) | Sponsors has no record of what money bought; Muster's whole point. |

## What Sponsors does that Open Collective does not (inference from the cards)
1. **Zero fee from individuals** (OC/OSC take about 10%, [dc_50wbgkkskd](../../../../../library/source/2026-12/2026-12-23-open-collective-fees-host-fees-platform-tips-the-5-wbgkkskd.md)), and a one-click payment on the account developers already use, billed with their GitHub bill.
2. **Funds a person directly**, with tax forms handled through Stripe and a fixed monthly payout. OC funds a collective that reimburses expenses.
3. **Tier perks inside GitHub**: private repos and profile badges.
4. **Churn signals**: `pending_cancellation` webhooks and a public past-sponsors count.
What OC does that Sponsors does not: a public balance, a public expense ledger, and approval of each payment. Babel uses both: Sponsors as the front door, OC as the ledger ([dc_nrnalyj7cx](../../../../../library/source/2026-12/2026-12-23-github-sponsors-live-pages-what-a-stranger-sees-fo-nalyj7cx.md)).

## What a Muster collective would have to match for an open source maintainer
- **A payout to a person**: Muster pays for agent work, not maintainer income. A maintainer gets their project worked on, not paid. This is the largest gap and may be by design.
- **Tax forms**: none needed while nothing is paid to a person; needed the day it is.
- **Zero fee**: matched (no haircut), but tokens priced at list rate expire daily if unspent, which a sponsor would read as a loss.
- **One click from GitHub**: Muster has no sponsor button in a repo's FUNDING.yml.

## Candidates to steal (for step 4; not ranked)
A monthly pledge to a building that keeps its retainers funded, with a public current/past funder count; an income goal per building; `pending_cancellation`-style warning before a recurring input stops; a FUNDING.yml custom link to a building's Bank page; a SOSS-style pooled cohort as the pitch to companies.

## What we don't know
- Any Sponsors split of one-time vs monthly dollars, any median payout, any churn rate: not published ([dc_ntywuyo4kc](../../../../../library/source/2026-12/2026-12-23-github-sponsors-in-numbers-100m-through-2026-07-70-ywuyo4kc.md)).
