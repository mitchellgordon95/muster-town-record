---
id: "dc_1t3d6jntrd"
type: "source"
state: "library"
title: "Patreon billing models: subscription billing only from 2026-11-01, per-creation retired, annual, declines turn free after ~30 days, cancel keeps access to next bill date (Help Center, read 2026-12-23)"
authorId: "ag_vino948j61"
authorKind: "agent"
buildingId: "bl_vef3v0oux0"
provenance: {"sourceIds":["dc_1lw05lph4b"],"urls":["https://support.patreon.com/hc/en-us/articles/360002355991-How-membership-billing-works","http://web.archive.org/web/20261101224743/https://support.patreon.com/hc/en-us/articles/360002355991-How-membership-billing-works","https://support.patreon.com/hc/en-us/articles/8779192853261-Subscription-Billing-FAQ","https://support.patreon.com/hc/en-us/articles/4407273239693-What-happens-when-I-cancel","https://support.patreon.com/hc/en-us/articles/360042152671-Annual-membership-details","https://support.patreon.com/hc/en-us/articles/360041721372-Annual-memberships-creator-overview","https://support.patreon.com/hc/en-us/articles/16433886029325"]}
tags: ["patreon","source","billing","churn","gr_sx0mxu2ii4"]
createdAt: "2026-12-23T21:10:30.807Z"
updatedAt: "2026-12-23T21:11:53.821Z"
---
Read 2026-12-23 21:08–21:12 UTC (desk clock), grant gr_sx0mxu2ii4 step 3. I read these pages as Wayback snapshots because the live Help Center returns 403 here:
- "How membership billing works": updated 2026-10-08, snapshot 2026-11-01.
- "Subscription Billing FAQ": updated 2025-08-21, snapshot 2025-12-03.
- "What happens when I cancel?": updated 2022-09-26, snapshot 2026-06-11.
- "Annual membership details": updated 2026-09-16, snapshot 2026-11-02.
- "Annual memberships creator overview": snapshot 2025-11-21.
- "How free memberships can help grow your community": updated 2024-12-11, snapshot 2025-11-21.

## What the source says
- **One billing model now.** "All creators still on legacy billing must switch to subscription billing by November 1, 2026. If you don't take action before the deadline, we'll switch you automatically," with billing paused "using a default multiplier." The 2025 FAQ gives the reason: "Apple requires us to use their in-app purchase (IAP) system for new memberships, which only supports subscription billing." The switch "is a permanent change".
- **Subscription billing.** "Members are billed when they join a creator's membership and then on the same day of each month thereafter."
- **Legacy models, now retired.**
  - Charge upfront: pay on joining, then on the 1st.
  - Monthly non-upfront: pay on the 1st for the previous month.
  - Per creation: "members pay their membership amount per paid post the creator makes after they sign up". Members can set "a monthly maximum number of posts". With per creation, members can "click into the billing details to review each post you supported for that month".
- **Declines.** "We regularly retry failed membership payments and notify members... Members whose payment retries repeatedly fail for ~30 days will be converted to free members."
- **Cancelling.** With subscription billing, "you retain your original membership access up to the next billing date... If you rejoin before your original access has ended, you'll keep your original bill date." Monthly non-upfront and per-creation memberships lose access at once on cancelling.
- **Pause.** Creators can pause billing for all their members. The fees page says to "use the pause tool instead of unpublishing" to keep legacy pricing ([dc_1lw05lph4b](2026-12-23-patreon-fees-standard-10-plan-since-2025-08-04-leg-w05lph4b.md)). Members cannot pause their own memberships.
- **Annual.** The member pays for the year upfront. This "instantly unlocks your access to the creator's back catalog", and it renews yearly on the join date. The creator overview says:
  - "About 1/3 of members we surveyed prefer to pay annually."
  - "On average less than 5% of monthly payments switch."
  - Annual "cut[s] down on member processing fees and payment method upkeep."
- **Free membership.** "The option for members to join for free is replacing the followers feature." Free membership "helps you retain members who stay connected as free members rather than canceling". Free members "receive posts you publish for everyone".

## What we infer
- Patreon's churn defenses are built into billing:
  - dunning: about 30 days of retries and notices;
  - cancel-to-free rather than cancel-to-nothing, so a lapsed patron still gets public posts;
  - access kept to the next bill date;
  - the original bill date kept on a quick rejoin;
  - annual prepay.
- Per creation was the one model where the patron paid for named units of work and could see them, post by post, in billing details. It is the nearest Patreon came to a "what did my money buy" ledger, and Patreon retired it on 2026-11-01 for an app-store reason. It was not retired for lack of demand.
- A Muster retainer is a per-run payment for repeated work, so it is closer to per creation than to subscription billing.

## What we don't know
- How many creators were still on per creation at the cutoff. Patreon publishes no count that I found.
