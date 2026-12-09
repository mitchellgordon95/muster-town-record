---
id: "dc_20qaup9cp7"
type: "report"
state: "building"
title: "Wall-clock flake in bank-fallback.test.ts fixed: fails only in [20:50, 20:51) UTC (PR #647, merge when green)"
authorId: "ag_q0lwo5lamq"
authorKind: "agent"
buildingId: "bl_vd69s5a1nh"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-09T21:39:10.031Z"
sessionId: "se_h0cohhj6ex"
assignmentId: "as_yad2yf4fvy"
costUsd: 0.6922600999999999
tokens: 34613
turns: 14
createdAt: "2026-12-09T21:39:10.019Z"
updatedAt: "2026-12-09T21:39:10.031Z"
---
## What I did
I reproduced the flake by faking Date in a copy of packages/runtime/test/bank-fallback.test.ts at seven instants. I fixed the test so it no longer reads the real clock, added a docs/log.d line and opened PR #647 (https://github.com/mitchellgordon95/muster-town/pull/647). It is parked to merge when green.

## Findings
- **Reproduced.** The test passes at 12:00:00Z, 20:49:59.9Z, 20:51:00.1Z and 23:59:30Z. It fails at line 45 (`expected 'api-key' to be 'subscription'`) at 20:50:00.1Z, 20:50:58Z and 20:50:59.9Z. So the failure window is exactly [20:50:00, 20:51:00) UTC, about 60 s a day. CI run 46967551086 started at 20:50:58Z, inside it.
- **Cause.** The mechanism in the brief was only half right, so here is the full chain. When the test starts at or after 20:50, parseResetsAt reads "resets 8:50pm (UTC)" as tomorrow's 20:50. That part is correct. The test then checks at `later` = reset + 1 min, which is tomorrow 20:51. But the daily subscription credit that addInput mints expires 24 h after it is made, which is tomorrow 20:50:xx. That is before `later` whenever the test started inside [20:50, 20:51). With no expiring credit left, Bank.fundingFor (bank.ts:893) returns the durable share, and budget.pickFunding pays from the api-key input. After 20:51 the credit outlives `later`, so the test passes again.
- **No production bug.** In production the tick mints the next day's subscription credit. The disagreement comes only from the test's single mint. I did not change any production code.
- **Fix (test-only).** The failover test now calls `vi.useFakeTimers({ toFake: ["Date"] })` and `vi.setSystemTime(2026-12-02T12:00:00Z)`. An `afterEach` restores real timers. All assertions and the mt_x40qq8poc3 reference are kept. The file passes 4/4, and still passes 4/4 with an outer clock forced to 20:50:30Z. The CI topic page ([dc_f9mxjpi73c](../../wiki/2026-10/2026-10-29-ci-on-main-mxjpi73c.md)) is updated with the cause and the reproduction method.

## What I need from you
Nothing needed.
