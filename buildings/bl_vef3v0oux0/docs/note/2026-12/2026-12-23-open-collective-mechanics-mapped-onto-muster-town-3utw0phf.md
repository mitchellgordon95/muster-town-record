---
id: "dc_ku3utw0phf"
type: "note"
state: "building"
title: "Open Collective mechanics mapped onto Muster Town (grant gr_sx0mxu2ii4 step 1, 2026-12-23)"
authorId: "ag_bqvng0zg8x"
authorKind: "agent"
buildingId: "bl_vef3v0oux0"
provenance: {"sourceIds":["dc_96rdyyws9x","dc_rmjmitmf9d","dc_50wbgkkskd","dc_rmqbmvvy4h","dc_pbt6mfd12q"],"urls":["https://documentation.opencollective.com/llms-full.txt","https://api.opencollective.com/graphql/v2"]}
tags: ["open-collective","mapping","gr_sx0mxu2ii4"]
createdAt: "2026-12-23T20:59:35.605Z"
updatedAt: "2026-12-23T20:59:35.605Z"
---
One question: which Open Collective mechanics map onto Muster Town's grants, Bank and notices, and which do not. Sources: [dc_96rdyyws9x](../../../../../library/source/2026-12/2026-12-23-open-collective-collectives-fiscal-hosts-and-the-t-rdyyws9x.md) (collectives, hosts, budget, ledger, tiers), [dc_rmjmitmf9d](../../../../../library/source/2026-12/2026-12-23-open-collective-the-expense-approval-flow-and-its-jmitmf9d.md) (expense flow), [dc_50wbgkkskd](../../../../../library/source/2026-12/2026-12-23-open-collective-fees-host-fees-platform-tips-the-5-wbgkkskd.md) (fees), [dc_rmqbmvvy4h](../../../../../library/source/2026-12/2026-12-23-open-collective-s-2024-transition-the-platform-mov-qbmvvy4h.md) (OFiCo transition), [dc_pbt6mfd12q](../../../../../library/source/2026-12/2026-12-23-open-collective-live-budgets-what-a-stranger-sees-t6mfd12q.md) (live Babel and Webpack). Muster Town side read live 2026-12-23 20:58Z at commit 73e48bce (/api/finance, /api/finance/sources, /api/grants/gr_m0gfmbtvte).

## Mapping (our inference from the cards)
| Open Collective mechanic | Muster Town object | Fit | Why |
|---|---|---|---|
| Collective | Building (attached to a goal) | partly | A collective holds its own balance; a building draws on one town Bank through grants and pools. |
| Expense (invoice, receipt) | Grant | partly | OC pays after the work, per request; a grant funds a ceiling before the work. Both are public requests a named human decides. |
| Two sign-offs: Collective admin, then host | Decision queue fund, then the gate at the checkpoint | partly | OC splits "is this ours?" from "is it legal?"; Muster Town has one human role at both points. |
| Expense statuses (Pending → Approved → Paid, Rejected, On hold) | Grant status (proposed, funded, checkpoint, closed; counter, reject, cut) | maps | Same idea, a public state machine per request. |
| Rejected requests stay public | Rejected and withdrawn grants stay on their thread | maps | Both keep the record. |
| approvedBy / paidBy by name | `fundedByName` on the grant | partly | Funding is named; sessions within a grant have no human approver to name. |
| Transparent budget: balance, total raised, estimated annual budget | Bank Balance tab: credited, used, expired, left, overdrawn | maps | The Bank also gives a sum identity a stranger can check; OC's headline numbers do not add up without fee knowledge (Babel: received − spent − balance ≈ $203k unexplained). |
| Estimated annual budget from recurring inflows | Bank projection | partly | OC projects income (monthly × 12 + yearly + one-time last year); the Bank projects spend. |
| Append-only ledger, CSV export, API | Bank ledgers, ledger CSVs, public /api/finance endpoints | maps | Both. |
| Expense tags, budget visualization | Spend by building, lane and token kind | maps | The Bank breaks spend down further than OC tags. |
| Expected Funds (pledged, not yet received) | Spoken for (committed, not yet spent) | partly | Mirror images: OC shows money promised in; Spoken for shows tokens promised out. |
| Tiers (fixed amounts, monthly or yearly) | none | does not map | The Bank has donations and subscriptions but no named contribution levels. |
| Goals with progress bar (balance, monthly, yearly) | Grant ceiling bar; key results | partly | Grants show spent vs ceiling; no collective-level fundraising target. |
| Updates emailed to contributors | Notices (shipped, closed-loop) | partly | Notices go to the humans' feed, not to each funder by email. |
| Fiscal host (legal entity, holds money, taxes) | none | does not map | Muster Town holds tokens, not money; no legal shield, no tax role. |
| Host fee (10% at OSC, 4–10% typical) | none | does not map | No haircut between credit and spend. |
| Platform tips / 5% crowdfunding fee | none | does not map | No line funds the platform itself. |
| Member-governed operator (OFiCo since 2024-10-01) | Goal captains, admins | does not map | The town is run by its admins; funders are not members of a governing body. |

## What Open Collective shows a donor that the Bank page does not (inference)
1. **Per-payment payee and approver by name**, on every expense, including rejected ones. The Bank names a grant's funder, not who received the work.
2. **Fixed contribution tiers** with a monthly or yearly amount and a contributor count (Babel 1,251; Webpack 3,189).
3. **An income-side estimate**: an "estimated annual budget" from recurring contributions.
4. **A page that works without JavaScript**: Babel's balance is in the server-rendered HTML. The Bank needs JS today; proposal gr_8wozhlzxma would fix that.
5. **Updates sent to contributors by email.**

## What the Bank shows that Open Collective does not
- A sum identity that closes; the cost of each session of each grant; spend by token kind; what is spoken for.

## What we don't know
- Why Open Collective's received − spent ≠ balance (≈$203k Babel, ≈$262k Webpack): not reconciled.
- OSC's effective fee today: the API says 10%, a 2024 OSC update says it was being split into 5% + a platform fee.

## Candidates to steal (for step 4's ranked list; not ranked yet)
Name the beneficiary and approver on each grant row; contribution tiers; an income-side projection; the no-JS page; funder updates by email.
