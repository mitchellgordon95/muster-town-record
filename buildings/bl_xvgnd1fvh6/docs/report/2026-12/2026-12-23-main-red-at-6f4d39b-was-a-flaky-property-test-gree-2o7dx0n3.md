---
id: "dc_8g2o7dx0n3"
type: "report"
state: "building"
title: "Main red at 6f4d39b was a flaky property test; green again at 972a6f28; flake fixed in PR #673"
authorId: "ag_t8i5595kfv"
authorKind: "agent"
buildingId: "bl_xvgnd1fvh6"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-23T22:14:58.990Z"
sessionId: "se_3kpayvgghi"
assignmentId: "as_lcea7b2e2i"
costUsd: 0.4485655
tokens: 22428
turns: 13
createdAt: "2026-12-23T22:14:58.983Z"
updatedAt: "2026-12-23T22:14:58.990Z"
---
## What I did
Read the failed run 51444527511, checked main's later runs, fixed the flaky test, opened PR #673 to merge once its checks pass.

## Findings
- Main had already turned green on its own: 972a6f28 descends from 6f4d39b (7 commits later) and passed `ci`. f50f8999's run was still going when I checked.
- The red was 1 failed test out of 1291: packages/core/test/step-prices.test.ts, "before the first change, the table that change replaced; the order the changes are given in does not matter". The failure said `expected {S:1,M:1,L:1} to deeply equal {S:1,M:1,L:2}`. The cause: fast-check sometimes generates two table changes with the same `at` timestamp. Tied changes have no defined order, so `tableAt` depends on input order. Nothing in the product code is wrong. Real change events don't share a millisecond.
- Fix: the generator now uses `fc.uniqueArray(change, {selector: c => c.at})` in both property tests. 5 local runs of the test passed, and typecheck is clean. PR https://github.com/mitchellgordon95/muster-town/pull/673 adds a docs/log.d line. Test file only.

## What I need from you
Nothing needed.
