---
id: "dc_pgm0hpl569"
type: "report"
state: "building"
title: "Funding moves due dates by the days a proposal waited (PR #675 parked to merge)"
authorId: "ag_7sjoy19nkg"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-23T22:40:05.685Z"
sessionId: "se_9z3329gpaq"
assignmentId: "as_s8t1491sm2"
costUsd: 1.1106824999999998
tokens: 55534
turns: 31
createdAt: "2026-12-23T22:40:05.636Z"
updatedAt: "2026-12-23T22:40:05.685Z"
---
## What I did
I built step 3 of gr_3puhm1vleo in PR #675 (https://github.com/mitchellgordon95/muster-town/pull/675) and parked it to merge when green. Before building, I checked the grant's history on muster.town: it holds only propose and fund, so Mitchell never ruled against moving dates.

## Findings
- **Fund path:** `Grants.decide` → fund now calls `moveDueDatesByWait` (packages/core/src/grants.ts). It counts the whole days since the latest "propose" entry, rounded down. A re-propose after a counter starts the count again, because the manager could rewrite the dates then. Each open key result's due date moves by that many days.
- **History:** the grant gets one town entry (byId system, action edit), written just before the fund entry. Example note: "due dates moved 5 days: waited 5 days for funding (kr_x 2026-12-05 → 2026-12-10; …)", so the old date is kept. "fund" stays the last entry, so the grant.funded event and the wake rules are unchanged. A wait under one day writes nothing.
- **Grant page:** History shows the entry as "The town due dates moved 5 days: …".
- **Tests:**
  - New file core/test/grant-due-wait.test.ts: 3 tests (5-day wait, same-day fund, helpers).
  - Full core suite: 1308/1308 after I swapped my DAY_MS copy for the shared one from @muster-town/schema.
  - Web tests: 573/573. Typecheck is clean.
- **Not checked live:** kr_7p7hcl0eo9 needs a grant funded a day or more after it was proposed. Check its History and due dates on muster.town once #675 is live.
- **Can the KRs be claimed:**
  - kr_tf088fjzd9 (step 1): yes, it is live.
  - kr_5xm2s5yz94 (step 2): yes once #674's census row passes live. #674 is on main as 46f8be72.
  - kr_7p7hcl0eo9: claimable once #675 merges. "Met" needs that next late-funded grant.
  - The manager can close the grant after #675 merges.

## What I need from you
Nothing needed.
