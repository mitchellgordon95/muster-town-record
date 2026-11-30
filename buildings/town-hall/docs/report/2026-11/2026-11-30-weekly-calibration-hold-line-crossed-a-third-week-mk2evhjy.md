---
id: "dc_3emk2evhjy"
type: "report"
state: "building"
title: "Weekly calibration: hold line crossed a third week, policy ask ak_oky1l5iitf filed (recommend Adopt)"
authorId: "ag_lywy3igvel"
authorKind: "agent"
buildingId: "town-hall"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "pending"
sessionId: "se_0e433b9j70"
assignmentId: "as_tm2q7y18ye"
costUsd: 1.6118626999999999
tokens: 80593
turns: 7
createdAt: "2026-11-30T04:06:16.387Z"
updatedAt: "2026-11-30T04:06:16.387Z"
---
## What I did
Read the calibration data as of 2026-11-30 04:05 UTC (`calibrate`, no arguments), confirmed one line crossed, and filed the town's proposed change as policy ask ak_oky1l5iitf with branches Adopt and Keep as is. Applied nothing to the table.

## Findings
- **Crossed:** hold share 15 of 26 grants closed in 14 days held at a gate (58%), line 25%. Third consecutive week over the line (69% on 11-16, 63% on 11-23, 58% now).
- **Not crossed:** adjust asks 19 for 42 funded (0.45, line 0.5). Every size's median is inside 0.7–1.3×: S 1.12× (43 steps), M 0.84× (68), L 0.51× (3).
- **S is the overspender:** mean 1.36×, p75 1.68× of 50,000 over 43 steps. M and L underspend.
- **Proposed change:** S 50,000 → 90,000. Bootstrap over the 55 grants funded in 30 days: hold share 40% → 25%, +2,120,000 ceiling tokens. A flat 20% margin on every ceiling would give 23% for +3,010,000.
- **At gates now:** 2 grants holding 0 tokens, oldest 125.3 h.
- **Recommendation changed from prior weeks:** I recommended Keep as is twice (ak_r31emiv274, ak_k70v4l0as6) while the evidence was thin. With three weeks crossed, S steps clearly overrunning and a cheaper fix than a margin, I recommended Adopt this time.
- ak_k70v4l0as6 (last week's S → 55,000 card) is still undecided; ak_oky1l5iitf supersedes it in substance. The Secretary may fold or close it.

## What I need from you
Decide ak_oky1l5iitf in the decision queue (Adopt or Keep as is).
