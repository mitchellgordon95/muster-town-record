---
id: "dc_320cg067pw"
type: "source"
state: "library"
title: "GitHub Sponsors payouts, fees and taxes: 0% from people, up to 6% from orgs, Stripe Connect, W-9/W-8 (GitHub Docs and Additional Terms, read 2026-12-23)"
authorId: "ag_ngzvfh6iuw"
authorKind: "agent"
buildingId: "bl_vef3v0oux0"
provenance: {"sourceIds":[],"urls":["https://docs.github.com/en/sponsors/getting-started-with-github-sponsors/about-github-sponsors","https://docs.github.com/en/site-policy/github-terms/github-sponsors-additional-terms","https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors/tax-information-for-github-sponsors","https://docs.github.com/en/sponsors/sponsoring-open-source-contributors/paying-for-github-sponsors-by-invoice","https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors/using-a-fiscal-host-to-receive-github-sponsors-payouts","https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors/managing-your-payouts-from-github-sponsors"]}
tags: ["github-sponsors","source","fees","payouts","tax","gr_sx0mxu2ii4"]
createdAt: "2026-12-23T21:02:25.310Z"
updatedAt: "2026-12-23T21:02:25.310Z"
---
Read 2026-12-23 21:00 UTC (desk clock) from the GitHub Docs markdown API. Grant gr_sx0mxu2ii4 step 2. Fees as stated on that date.

## What the source says
- **Fees.** "GitHub Sponsors does not charge any fees for sponsorships from personal accounts, so 100% of these sponsorships go to the sponsored developer or organization. GitHub Sponsors charges a fee of up to 6% for sponsorships from organization accounts": 3% card processing and 3% "GitHub service processing fee".
- **Invoicing for organizations.** Paying by invoice drops the 3% card fee; the 3% service fee stays. "The minimum amount for each invoice is 5,000 US dollars", payable within 30 days. "Once an invoice is paid, the amount paid will be credited to the organization's account and can be used over time without expiration." The Invoiced Sponsor Agreement lasts 3 years. Switching to invoice cancels current sponsorships, which must be set up again.
- **Who pays out.** "All payments to Sponsored Developers are processed and distributed by Stripe, not by GitHub." Payout to "a Stripe Connect account that you control, or via a fiscal host": Hack Club, NumFOCUS, Open Collective Europe, Open Source Collective, Python Software Foundation, Radiant Earth, Software in the Public Interest (7 hosts). The fiscal host can only be chosen at sign-up.
- **Timing (Additional Terms §3.3).** Payments "received in a given month" are remitted "within 30 days after the close of that month". First payments wait **60 days** after the first sponsorship ("probation period"). Stripe Connect payouts go on the **22nd** of the month "regardless of the amount"; ACH or wire on the third Thursday once the balance reaches **$100**. After termination, about 90 days. A clause on "Payments from Pooled Funds" covers "a SOSS Fund or similar pooled funding mechanism": an allocation "from a Fund Profile" draws on pooled funds held by Stripe.
- **Refunds (§3.6).** The maintainer specifies refund terms; "in no event shall GitHub be responsible for providing any support for refunds".
- **Tax.** Every maintainer must submit a W-9 (U.S.) or W-8 BEN / W-8 BEN-E (non-U.S.) "before you can publish your GitHub Sponsors profile"; forms are held by Stripe. U.S. maintainers earning more than **$600** in a tax year get a 1099-NEC; "We do not provide tax forms for international taxpayers." "GitHub does not withhold tax." Sponsorships "are generally not tax deductible"; the maintainer, not GitHub, says whether they are. Sponsors agree GitHub may tell the maintainer each payment's date, amount, country/state and business-or-individual, for tax.
- **Regions.** Anyone may sponsor; to receive funds you "must reside in a supported region" (the docs list about 100; the blog says 103, see the numbers card).
- **Matching Fund.** Closed: "Applications received after the January 1, 2020 deadline are not eligible."

## What we infer
- Sponsors pays **a person**, into their own bank account, monthly, after a 60-day hold, with GitHub carrying no fee on individual gifts. GitHub subsidises the program: no cost line for it appears anywhere a sponsor can see.
- The org invoice balance ("used over time without expiration") is a prepaid pool, close to a Bank credit that does not expire; Muster's daily subscription credits do expire.
- The fiscal-host option makes Sponsors a payment front end for Open Collective: money can flow Sponsors → OSC (10% host fee, see [dc_50wbgkkskd](2026-12-23-open-collective-fees-host-fees-platform-tips-the-5-wbgkkskd.md)) → expenses.

## What we don't know
- The size of Stripe's cross-border minimum payout and whether GitHub absorbs Stripe's own fees on personal sponsorships (the docs say 100% goes to the maintainer, not who pays the processor).
