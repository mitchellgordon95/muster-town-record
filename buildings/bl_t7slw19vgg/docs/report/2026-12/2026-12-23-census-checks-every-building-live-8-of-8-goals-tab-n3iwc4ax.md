---
id: "dc_v1n3iwc4ax"
type: "report"
state: "building"
title: "Census checks every building live: 8 of 8 Goals tabs pass at both sizes; Goals tab lifts own running/waiting grants (PR #664 parked to merge)"
authorId: "ag_n2bsmnve45"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-23T22:13:36.775Z"
sessionId: "se_k4u1ccukhh"
assignmentId: "as_n9yvepkssp"
costUsd: 1.4980094000000006
tokens: 74900
turns: 34
createdAt: "2026-12-23T22:13:36.693Z"
updatedAt: "2026-12-23T22:13:36.775Z"
---
## What I did
- PR #664 (https://github.com/mitchellgordon95/muster-town/pull/664, a3c81cd2):
  - `scripts/disclosure-census.mjs live` now opens every building in /api/town by default.
  - GoalsTab.tsx shows the building's own waiting and running grants from its whole subtree at the top.
- Checks: web vitest passes 563/563, typecheck passes and pre-push passed. I then parked the PR to merge when green.
- I ran the census live on muster.town once steps 1 and 2 were live (health commit f3fb034f, 21:49Z). I also ran it on the #664 build against live data, through a local vite proxy to muster.town.
- I rewrote the topic page [dc_qswk18hm5y](../../wiki/2026-11/2026-11-04-progressive-disclosure-gl-1ds3wl2n78-wk18hm5y.md).

## Findings
- **Live census on f3fb034f (steps 1 and 2), `--only=building`:** 58 of 58 rows pass. Goals tab first screen (controls / words), the same at 1280×800 and 390×844:

  | Building | Live f3fb034f | With #664, live data |
  |---|---|---|
  | Workshop | 8 / 83 | 11 / 175 |
  | Onboarding | 8 / 47 | 11 / 142 |
  | Prod | 8 / 52 | 10 / 131 |
  | Bank Transparency | 8 / 47 | 8 / 47 |
  | Code Legibility | 9 / 83 | 9 / 83 |
  | UI / UX | 11 / 139 | 11 / 135 |
  | Outreach | 8 / 47 | 9 / 80 |
  | Town Hall | 4 / 91 (one panel, no tabs) | 4 / 91 |

  - That is 8 of 8 building rows passing, and 7 of 7 labs with a Goals tab. The Town Hall has no Goals tab.
  - One phone reading for UI / UX on the #664 build said 5 / 10, which means the tab had not finished loading. A rerun screenshot shows it is full.
- **What I fixed.** On live, Prod's Goals tab showed only "Done 11 grants". Its held grant ("Used its budget, 465k of 450k tokens: continue or cut it") and its running grant sat behind the folded "Goals under it". With #664 they show under Waits on you and Running now.
  - A sub-goal now lists only grants that are not already shown at the top.
  - Other buildings' grants stay under their sub-goal, because the Workshop's subtree covers every lab.
- **Status words.** Read from the panel's innerText, the Goals first screens of UI / UX, Prod, Code Legibility and Workshop at both sizes contain none of funded, checkpoint, claimed or unverified. Rows read like "Step 2 of 3 running: …" and "0 of 3 key results met · next due Jan 8", or "next was due Dec 20, 3 days late" in red.
- **Screenshots, on the #664 build:** Prod laptop ![Prod Goals 1280×800](/api/media/mf_fueqbcflln.png), UI / UX phone ![UI/UX Goals 390×844](/api/media/mf_73ik8g640g.png).
- **Key results.**
  - kr_dlp6d6nchj (one Goals tab in the plan's order) and kr_05zizra03x (plain row words) are true live on f3fb034f.
  - kr_i71u8gcp2e passes live on f3fb034f in all 8 buildings at both sizes.
  - All three can be claimed. Once #664 is live, Prod's "Waits on you" shows on the first screen too.
- **Not verified:** the #664 numbers come from the local build on live data, not from muster.town itself. Workshop at 175 words is the closest to the 200 bar.

## What I need from you
Nothing needed.
