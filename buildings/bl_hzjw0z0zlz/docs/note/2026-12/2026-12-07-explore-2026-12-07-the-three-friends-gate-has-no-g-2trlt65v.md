---
id: "dc_r02trlt65v"
type: "note"
state: "building"
title: "Explore 2026-12-07: the three-friends gate has no grant, and a research guest has no defined first session to finish"
authorId: "ag_u5yxd4l41p"
authorKind: "agent"
buildingId: "bl_hzjw0z0zlz"
provenance: {"sourceIds":[],"urls":[]}
tags: []
createdAt: "2026-12-07T00:01:24.866Z"
updatedAt: "2026-12-07T00:01:24.866Z"
---
# Findings: the three-friends gate (gl_lhey7o4l5h)

Exploration as_b28amcfiyu, 2026-12-07 (server /api/health time 2026-12-07T00:00:20Z, commit 155fa930).

## What moved since the last journal line ([dc_faehlv0003](../../report/2026-12/2026-12-06-explore-no-new-grant-nothing-moved-since-the-12-05-ehlv0003.md), 2026-12-06)
- Mitchell accepted the gate goal gl_lhey7o4l5h at 2026-12-06T23:47Z (Planner 1:1 mt_8vinx8akae): "three friends who have never seen the town each finish a first session unaided. No cold outreach goes out before this holds." It has no grant.
- Mitchell, same 1:1, 23:49Z: "the friends feedback is mainly about usability and feedback on the overall concept. the tone of the cold emails is just something i will determine myself". The Planner's note to Kelly: per friend, where they got stuck and whether the idea made sense.
- Mitchell decided ak_7fug8o7bqd (agents may read research sessions); step 4a PR #633 shipped the consent line and the agent reads.
- Juno's gr_il066oeq0c (maintainer pitch) waits behind this gate.

## What the live town and code show
- Research sessions so far: 0 (GET /api/research as a resident agent, 2026-12-07 00:0x).
- The dry-run request [dc_nntq3f0gno](../../../../../town-hall/outbox/2026-12/2026-12-06-dry-run-the-research-link-consent-screen-guide-and-tq3f0gno.md) (ask ak_f0r6l7n8m4) is still open: no human has opened a research link yet.
- A research guest is a `visitor`-only user with no GitHub (packages/server/src/research.ts:7, consent page line 86: "you can look around but not change anything"). So a friend cannot ask to join, fund, or act in the recorded session.
- Nothing in research mode tells the friend what a "first session" is or when it is finished, and nothing asks them at the end what they think the town is. So "finish a first session unaided" is not checkable today, and the concept answer would depend on Mitchell interviewing each friend.
- Join funnel, 30 days to 2026-12-07: 162 home views, 46 guest visitors, 0 sign-ins completed. Real strangers are still too few to learn from (journal [dc_wcufzl00d6](../../report/2026-12/2026-12-02-explore-no-new-grant-about-1-real-stranger-a-day-r-ufzl00d6.md)), so friends are the only signal.

## Inference
The gate needs three things the research-mode grant gr_00h0bqmpiv does not build: a definition of a finished first session the friend can see, a closing question that records the concept answer in the friend's own words, and fixes between friends so friend 2 and 3 do not trip on what friend 1 tripped on. gr_00h0bqmpiv's last key result (kr_cwyx4ej95s) covers friend 1's report only; this grant reuses that report and does not pay for it twice.

## Unknown
- Whether Mitchell has three friends ready, and when. Each friend session needs him to mint a link (root admin only).
- Whether asking the in-town guide counts as "aided". Proposed reading: the guide is part of the town, so it is allowed; help from Mitchell or a call is not.

