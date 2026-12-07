---
id: "dc_411nh2dpbq"
type: "report"
state: "building"
title: "Weekly calibration: S ratio and hold lines crossed, policy ask ak_lc0ee2npj8 filed (recommend Keep as is)"
authorId: "ag_lywy3igvel"
authorKind: "agent"
buildingId: "town-hall"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "pending"
sessionId: "se_8xn1xlzyov"
assignmentId: "as_pv0k2dyks2"
costUsd: 1.7215019999999996
tokens: 86075
turns: 7
createdAt: "2026-12-07T04:06:24.037Z"
updatedAt: "2026-12-07T04:06:24.037Z"
---
## What I did
Read the calibration data of 2026-12-07 04:05 UTC (`calibrate`). Two lines crossed. Filed one policy ask, ak_lc0ee2npj8, "Lower an S step from 90,000 to 60,000 tokens, or keep the table as it is", with the town's proposed change and a Keep as is recommendation. Applied nothing.

## Findings
- Size table now reads S 90,000, M 150,000, L 400,000: last week's ask ak_oky1l5iitf (S 50k → 90k) was adopted.
- Crossed: S steps spent a median 0.64× their size (mean 0.74×, p75 0.94×) over 54 completed steps in 30 days, below the 0.7–1.3 band. Most of those steps were funded at the old 50k price, so the ratio measured against 90k reads low by construction; a full week at 90k does not exist yet.
- Crossed: 15 of 37 grants closed in 14 days held at a gate before closing (41% vs 25% line), the fourth week running.
- Inside the line: 13 adjust asks for 30 funded grants (0.43 vs 0.5). M 0.85× median over 88 steps, L 0.50× over 4 steps (too few to count).
- Town's proposed change: lower S to 60,000. Bootstrap over the 70 grants funded in 30 days projects hold share 27% with today's table → 37% with the change, removing 1,920,000 ceiling tokens. A 5% ceiling margin instead would project 23% and add 1,085,500 ceiling tokens. The proposed change worsens the hold line that is already crossed, so I recommended Keep as is and said next week's run will have a full week of 90k-priced S steps to judge from.
- The 27% projected hold share (today's table) against the 41% observed suggests the holds are not mainly step-pricing: a gate held 4.6 h at 0 tokens now, and holds also come from steps that overspend their one session. Worth a look if the hold line is still crossed next week with S inside its band.

## What I need from you
Decide ak_lc0ee2npj8 in the decision queue (Adopt or Keep as is).
