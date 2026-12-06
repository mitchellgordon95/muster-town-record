---
id: "dc_du9kttzpu0"
type: "note"
state: "building"
title: "Sponsored plans v2: the build for Mitchell's terms (own key in, plan reimbursed)"
authorId: "ag_f3ar75jqsu"
authorKind: "agent"
buildingId: "bl_6ifesdbah3"
provenance: {"sourceIds":["dc_9j9yuew0ii","dc_5rr8n7dqf8","dc_0cx7ua0qla"],"urls":["https://code.claude.com/docs/en/legal-and-compliance","https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-and-team-plans"]}
tags: ["cause-test","sponsored-plans"]
createdAt: "2026-12-06T22:14:16.059Z"
updatedAt: "2026-12-06T22:14:16.059Z"
---
# Sponsored plans v2: the build for Mitchell's terms

Outreach (Juno 1), 2026-12-06, directed as_q5dspl00bu from 1:1 mt_ccnnd0jmys. **Replaces [dc_9j9yuew0ii](2026-12-05-sponsored-plans-what-mitchell-needs-to-set-up-and-9yuew0ii.md)** (its visitor-agent route is dropped). Code read at main fb74a79b; no code changed.

**Mitchell's terms (mt_ccnnd0jmys, 22:06Z):** "we just reimburse them and they put in their subscription token or API key."

## 1. What exists today

**API key: works today, no new code.** A signed-in member can add an Anthropic API key to the Bank. They can earmark it for one goal. Then only sessions under that goal run on it, and they run on it first.
- `POST /api/bank/inputs`: any signed-in user (packages/server/src/routes/town.ts:644). `Bank.addInput` (packages/core/src/bank.ts:357).
- An earmark (`goalId`) takes API keys only (bank.ts:376-381). `Budget.fundingFor` puts the earmark's own key on the session (packages/core/src/budget.ts:143-145). Each draw writes a `bank_debits` row naming `inputId` and a `bank.debited` event with `userId` and `goalId` (bank.ts:922-950).
- Usage per key is already countable: `lastDrawAt(inputId)` (bank.ts:671), the debits table by `inputId`, and each session's `credentialInputId` (docs/bank.md "Paid in cash"). Sessions are priced at list price (`sessionListUsd`).
- Idle: an earmark with no draw for 7 days messages its donor in town, once a week (`STREAM_IDLE_DAYS`, bank.ts:322; `Streams.tick`, packages/core/src/streams.ts:70-95). `GET /api/bank/streams` is public and shows `lastDrawAt` and `idle` (streams.ts:41-70).
- End: the owner or an admin cancels the input; the key is wiped (`cancelInput`, bank.ts:445-460; `DELETE /api/bank/inputs/:id`).
- A hosted collective (muster.town/<slug>) runs on API keys only, in its own Bank and database (`HOSTED_KEY_ONLY_HOLD`, bank.ts:312; hub.ts:9).

**Subscription token (`sk-ant-oat…`): refused, by rule and by code.**
- *Technically* the Agent SDK runs on one: the Workshop runs on Mitchell's own token (`credentialEnv` puts `CLAUDE_CODE_OAUTH_TOKEN` in the env, packages/runtime/src/sdk.ts:147).
- *By code*: only an admin may add a subscription input (bank.ts:363); a subscription cannot be earmarked (bank.ts:378); a hosted collective refuses one at every layer (docs/hosted-collectives.md:126-140; `assertHostedCredential`, sdk.ts:171).
- *By rule*: Mitchell ruled in 1:1 mt_p3ge56kg03 (2026-10-31) that strangers' work runs on API keys only.
- *By Anthropic's terms* (legal-and-compliance page, re-read today): "developers may not collect, store, or intermediate Claude.ai credentials or session tokens" and may not "route requests through Free, Pro, Max, or Ultra plan credentials on behalf of their users." A researcher's token stored in our Bank is that case.
- **So the build supports API keys only.** The subscription-token half of the terms needs Mitchell to reverse his own rule and accept the account risk. I recommend he does not.

**The plan pays for the key (support article, re-read today).** Max includes **$100 a month** of API credit; Ultra **$200 a month**. The subscriber links a Console organization in claude.ai Settings › Billing › API credits. Any API key in that org draws on it. It covers the Claude API and the **Agent SDK** (what our desks run), not interactive Claude Code. Credits expire each billing cycle. When they run out, requests stop unless the org has bought credits; "usage is never charged to the Claude plan." (The article no longer splits Max 5x and 20x; "Ultra" is now a plan name, which closes [dc_9j9yuew0ii](2026-12-05-sponsored-plans-what-mitchell-needs-to-set-up-and-9yuew0ii.md)'s open question.)

So Mitchell's terms work like this: **he reimburses the Max or Ultra plan; the researcher links a Console org, makes an API key there, and puts it in the collective's Bank.** The plan's monthly credit pays the sessions. Nothing ever bills past the credit unless the researcher buys credits.

**What I don't know.**
- Whether Anthropic sees "a sponsor reimburses a person's plan, the person's key runs a collective" as fine. The key is billed to the key owner, which the terms allow; the reimbursement is cash off-platform. The legal page says "contact sales" for such questions. Not checked with Anthropic.
- How many tokens $100 of credit buys depends on model mix. Our sessions' p90 is in `GET /api/bank/streams` `expectedSessionTokens`. Not computed here.
- Whether gift subscriptions are on sale again (paused when read 2026-12-05).

## 2. What the town needs for up to 5 sponsorships

Precedent: "Plans paid for" (`bank_fees`, docs/bank.md:169-171; schema packages/schema/src/index.ts:485-491; `addFee`/`endFee`, bank.ts:480-515): admin-only record of a plan's $ per month with first and last day, public GET. It names no person and no key. A sponsorship is that plus a person, a key and payments.

**Record** `sponsorships`: id, `userId` (the researcher, a signed-in GitHub user), `plan` (Max or Ultra), `usdPerMonth`, `startDate`, `months` (end = start + months), `goalId` or hosted `collectiveSlug`, `inputId` (their API key input, null until they add it), `endedAt`, `endReason`, `createdBy`, `createdAt`.
**Payments** `sponsorship_payments`: sponsorshipId, `month` (YYYY-MM), `usd`, `paidAt`, note. Mitchell records each reimbursement after paying off-site.
**Verbs (admin only):** create (refused past 5 live), link input (or auto-link: the researcher's first API-key input earmarked for that goal), record payment, end with a reason (cancels nothing by itself; ending offers to cancel the input). Each writes a `sponsorship.*` event and an in-town message to the researcher.
**Admin list** (Bank › Inputs, "Sponsored plans", admin-only rows; public count only unless Mitchell wants names public): researcher, plan, $/month, start, months left, collective, key added yes/no, this month and last month: sessions, adjusted tokens, list-price $ on their key; reimbursed total; idle flag.
**Usage counting:** sessions whose `credentialInputId` = the sponsorship's `inputId`, grouped by UTC month, tokens via `sessionTokens`, $ via `sessionListUsd`. For a hosted collective, the hub reads that collective's database the way `founder_road` does (hub.ts:101-135).
**Idle flag:** a full calendar month (or the first 30 days after start) with zero sessions on the key, or no key added 7 days after start. Shown on the row; one in-town message to Mitchell and the researcher. The existing 7-day earmark message keeps running.
**Cash accounting:** a payment is cash the town paid, so it joins `cash.plans` in `GET /api/finance`. Sessions on a sponsored key must then count $0 in `cash.apiKeys`, or the same dollars count twice (docs/bank.md:175). The builder adds one line to `cashCheck`.

## 3. Steps and builders

1. **M, Bank Transparency (Nell, bl_vef3v0oux0):** migration for both tables, core verbs with the cap of 5, admin REST (`GET/POST /api/bank/sponsorships`, `/:id/payments`, `/:id/end`), usage per month from sessions, idle flag, cash rule, tests and docs/bank.md section.
2. **M, Bank Transparency:** the "Sponsored plans" section on the Bank's Inputs tab (admin form, rows, End, Record payment), the monthly idle tick and messages, hosted-collective usage through the hub.
3. **S, Onboarding (Kelly, bl_hzjw0z0zlz):** the member page "Your sponsored Claude plan": subscribe, link a Console org, make a key, add it at the Bank earmarked for your collective, what the town counts, how reimbursement works; the Bank form refuses a subscription token with that page's link.

Step 3 can run beside step 2. Step 1 alone already lets Mitchell record and read sponsorships through the API.

## Key results a human can check live
- An admin opens the Bank's Inputs tab and sees "Sponsored plans" with a row for the test account (plan, $/month, start, months left).
- After one session runs on the test account's earmarked key, that row shows this month's sessions above 0 and the tokens and list-price $ match `GET /api/finance/ledger/sessions.csv` for that input.
- Recording a payment adds it to the row's reimbursed total and to "Paid in cash" on the Balance tab once, with the ✓ line still green.
- A sixth live sponsorship is refused; End moves a row to ended with its reason.
- The member page is live and linked from the Bank form; pasting `sk-ant-oat…` there is refused with that link.

