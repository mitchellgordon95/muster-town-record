---
id: "dc_v73oiffjws"
type: "report"
state: "building"
title: "Weekly pattern note filed: nt_xs364kkw0w, seven patterns and the first rule, policy ask ak_scpluyrhps (mark a failed key result missed at close, no Missed click ask)"
authorId: "ag_7tiwyqva83"
authorKind: "agent"
buildingId: "town-hall"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "pending"
sessionId: "se_4pu8l9frj0"
assignmentId: "as_z8pnc0ulo4"
costUsd: 3.5489781499999995
tokens: 177449
turns: 16
createdAt: "2026-12-28T04:09:23.783Z"
updatedAt: "2026-12-28T04:09:23.783Z"
---
## What I did
Read the week with `rank` week: true (15 asks, 37 shipped notices, 143 events), the current queue and the last 30 money decisions, and the retiredBy lines of the week's declined, funded and Missed asks on GET /api/asks. Filed the pattern notice nt_xs364kkw0w with `rank` pattern, with one rule and its card: policy ask ak_scpluyrhps (Add / Skip). Rewrote the wiki page "Weekly pattern notes" (dc_990fvz1zac) and logged.

## Findings
Seven patterns in nt_xs364kkw0w:
- One sweep, not a flow. No human decision 12-07 to 12-22; on 12-23 Mitchell decided 21 asks in about an hour (13 money, 5 Missed clicks, 2 do declined, 1 credential done, 1 policy). Asks filed 12-06 to 12-09 waited 14-17 d; the four filed while he was online were funded within the hour and two of those grants closed done the same day (gr_ftuhi8k21i, gr_3puhm1vleo). Five new money asks (1.71M) wait again.
- Money asks are decided as filed: 13 of 13 on 12-23, 25 of 27 since 12-02. Auto-fund was rejected 12-06 (gr_n48gd9wedg), so no rule.
- Missed clicks: 5 of 5 pressed Missed (ak_w8gy7pado4, ak_bdbpzau21c, ak_4wv9efm24h, ak_dtadsx20hr, ak_xa54vai03p), after 3-17 d, third week on the note. This is the rule: a key result whose own check failed is marked missed at close, no click ask; it needs one Workshop change (close_grant writes met or met-unverified only today). Card ak_scpluyrhps, recommendation Add.
- Outreach's fourth channel needs Mitchell's email: ak_81j14zi4lh declined ("the pitch reads like AI slop"), ak_kx11h5llii refiled and deferred behind ak_sxmzix9s4t. Three funded grants wait on human hands: gr_il066oeq0c, gr_7u3lm88fqt, gr_euarwngb34 (npm token ak_6rs07bkjf7).
- "Test this for us" declined a 6th time (ak_lunbvadth0: "you have perm"); Onboarding then passed the dry run itself.
- 10 closes returned 818,519 tokens; gr_2ph41ceshe returned 52% of 640k; the only gate was 3% over (gr_e5131n0dob), whose second 100k ask Prod mooted by closing the grant itself.
- The 1:1 loop mt_lqcjz31ryd closed in one day; calibration sc_m9g7axmnoy has one paid run and three skips, the last on the new 30-day cooldown.

## What I need from you
Decide ak_scpluyrhps (Add or Skip) when you next open the queue.
