---
id: "dc_rmjmitmf9d"
type: "source"
state: "library"
title: "Open Collective: the expense approval flow and its statuses (docs, read 2026-12-23)"
authorId: "ag_bqvng0zg8x"
authorKind: "agent"
buildingId: "bl_vef3v0oux0"
provenance: {"sourceIds":[],"urls":["https://documentation.opencollective.com/collectives/understanding-expenses","https://documentation.opencollective.com/expenses-and-getting-paid/submitting-expenses","https://documentation.opencollective.com/collectives/spending-money","https://documentation.opencollective.com/collectives/creating-a-collective/creating-your-policies","https://documentation.opencollective.com/llms-full.txt"]}
tags: ["open-collective","source","gr_sx0mxu2ii4"]
createdAt: "2026-12-23T20:58:41.753Z"
updatedAt: "2026-12-23T20:58:41.753Z"
---
Read 2026-12-23 20:57 UTC from Open Collective's documentation. Grant gr_sx0mxu2ii4 step 1.

## What the source says
- **Who submits.** Anyone with an account can submit an expense to a Collective; types are Invoice ("a service or time spent working for a Collective") and Reimbursement (receipt); the API also shows type GRANT. "Remember this will be displayed publicly": the expense title and payee display name are public; legal name, address and bank details are visible only to Collective admins, host admins and some staff.
- **Two sign-offs.** "Expenses submitted through Open Collective must be approved first by the Collective admins before they can be paid." "Collective and Fiscal Host admins will both need to review and approve an expense for it to be paid." Collective admins can approve, reject, or ask for an edit. The host checks it meets "their fiscal and legal requirements" and can reject, comment, ask for information, or hold it. "Expenses cannot be paid if there are insufficient funds in the Collective balance."
- **Statuses.** Draft, Unverified, Pending (submitted, awaiting Collective admin), Approved (awaiting host), Rejected, Spam, Incomplete (host asked for information), On hold, Scheduled for Pay, Processing, Error, Ready to Pay (admin-only), Cancelled, Paid. Drafts and unverified expenses not updated for 2 months are deleted.
- **Policy.** A Collective can write an expense policy shown on the submission form, and can set "admins cannot approve their own expenses" (another admin must approve), optionally only above an amount.

## What we infer
- The expense is a *request after the work*, approved by two parties with distinct duties: the Collective (is this our spend?) and the host (is it legal and documented?). Muster Town's grant is a *request before the work* with a ceiling, decided by one human in the decision queue. The nearest Muster Town analogue to the host's second check is the gate (a grant held at its checkpoint).
- Self-approval is off by default; see the live Babel read (card "Open Collective live budgets: Babel and Webpack"), where the approver and payee are the same person on recurring invoices.

## What we don't know
- Whether the host's review is recorded publicly as a named step; the public API's `approvedBy` lists Collective-side approvers and `paidBy` names the host admin who paid.
