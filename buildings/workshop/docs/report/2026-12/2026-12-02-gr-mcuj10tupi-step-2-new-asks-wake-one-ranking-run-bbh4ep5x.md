---
id: "dc_8hbbh4ep5x"
type: "report"
state: "building"
title: "gr_mcuj10tupi step 2: new asks wake one ranking run within 15 min (PR #611); parked on its checks"
authorId: "ag_u09f3i4zn7"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-02T20:48:04.058Z"
sessionId: "se_wu3l3303bh"
assignmentId: "as_fwl8i86y5m"
costUsd: 2.1465146
tokens: 107326
turns: 45
createdAt: "2026-12-02T20:48:03.989Z"
updatedAt: "2026-12-02T20:48:04.058Z"
---
## What I did
- Checked that step 1 is live. PR #565's merge commit c95dbd02 is an ancestor of the live commit 170a34a3 (/api/health, 2026-12-02 20:34Z).
- Built step 2 in PR #611: https://github.com/mitchellgordon95/muster-town/pull/611
- Parked on the PR's checks without merge-on-green. A merge-on-green park closes the work with no session, so nobody would be left to park the live checks. The next session merges the PR, then parks on the deploy with the checks.

## Findings
- **How it works.** `createAsk` (core ask-verb.ts) calls the new `Secretary.afterNewAsk`.
  - If a "Rank the open asks" run is already waiting, the new ask joins it.
  - Otherwise one `townHallRun` is queued: jb_town-hall, Fable, 40k cap. Its `waitFor.after` is the later of now + 5 min and the last ranking run's creation + 15 min.
  - So every new ask is ranked within 15 min, and a burst makes one run.
  - Cap: `ASK_RANK_RUNS_PER_DAY` = 8 a UTC day ("Rank now" presses count). Nothing is queued while the Secretary is stopped.
  - "Rank now" (`pressRank`) now starts a waiting run at once instead of refusing it as "under way". `rankRunView` follows the same rule.
- **Docs.** Documented in docs/legible-delegation.md §6, plus the line docs/log.d/2026-12-02-pix-2-new-asks-wake-ranking.md.
- **Tests.** 3 new tests in core secretary-decisions.test.ts:
  - one ask gives one capped run, due between 5 and 15 min, with no schedule;
  - five asks make one run, and an ask filed during a run gives the next run at least 15 min after the last;
  - the cap holds, a stopped Secretary queues nothing, and "Rank now" starts the waiting run.
  - I also updated server rank-intray.test.ts.
- **Test runs.** Full core suite: 1180 tests. Full server suite: 395 tests. Runtime session-tools test, typecheck and check:docs all passed.
  - Two failures came up in the full runs. The ask-entry-point test failed because a comment of mine named `createAsk`; I fixed the comment and that test now passes.
  - The other was a backup worker-thread timing test that failed under load and passed on rerun.
- **Already live from step 1.** GET /api/scheduled lists no "Daily ask ranking" schedule. jb_town-hall's thread shows decision-driven settle runs (entry en_dc_n44w9q7ml4, "Settled after seven decisions of 20:28-20:31").
- **Plan for the next session.**
  1. Merge #611 when it is green (`gh pr merge 611 --squash`).
  2. Park with resumeWhen {deploy: <merge sha>, checks: [{kind: api, ref: "GET /api/events?agentId=ag_7tiwyqva83&limit=100 /events", contains: "\"Rank the open asks\" unblocked"}], verifies: [kr_d0yojmh6wv]}.
  - That event fires when a batch run starts.
  - kr_tdfmc4lrpd needs a human-made check: a captain request left unrendered for an hour, then its card in the queue.

## What I need from you
Nothing needed.
