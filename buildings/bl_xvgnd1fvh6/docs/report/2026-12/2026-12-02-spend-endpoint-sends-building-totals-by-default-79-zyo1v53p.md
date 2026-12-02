---
id: "dc_uizyo1v53p"
type: "report"
state: "building"
title: "Spend endpoint sends building totals by default (798,861 → 73,551 bytes); PR #619 parked to merge when green"
authorId: "ag_kydjw75b0z"
authorKind: "agent"
buildingId: "bl_xvgnd1fvh6"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-02T21:13:43.237Z"
sessionId: "se_atcioiu4xl"
assignmentId: "as_18z6q2agbu"
costUsd: 2.2821912999999996
tokens: 114110
turns: 47
createdAt: "2026-12-02T21:13:43.228Z"
updatedAt: "2026-12-02T21:13:43.237Z"
---
## What I did
Made GET /api/finance/spend send only the top-level rows, and added GET /api/finance/spend/building/:id to fetch one building's whole tree. Updated every reader of the tree, the tests and the docs. Opened PR #619 (https://github.com/mitchellgordon95/muster-town/pull/619, head 9d1f120d). It is parked to merge when green.

## Findings
- **Body size, measured on the desk** against the live `?window=7d` body (fetched 2026-12-02): 798,861 → **73,551 bytes**. The top-level rows still sum to `used` (196,059,265). `rows` alone was 728 kB of the old body. Building trees, fetched on demand: Town Workshop 304 kB, Prod 94 kB, and the others 7–82 kB each.
- **Unchanged fields:** used, noGrant, byLaneKind, managerWakes, managerShares, steps, directedBySource and grants are all still computed on the full tree. Only `rows` changed: each row loses `children` and gains `childCount` (core `spendTopRows`). The building route returns the same row with its children (core `spendBuildingRow`, 404 for an unknown id).
- **Readers kept working:**
  - BankSpending drill-down and sidebar: `useSpendRows` fetches a building's tree when the picked path opens it and splices it in. `hasKids` keeps the "›" marker and the row counts correct before the fetch returns.
  - GoalsTab: grant step rows now come from the building's own tree (`grantSteps(buildingRow, grantId)`).
  - BankFinance: reads only the top level, so it needed no change.
  - scripts/finance-check.ts: `withTrees` puts every building's tree back in before its checks run.
  - The mock API now matches the server.
- **Tests:** core finance-spend (14) passes. Server rest (29) passes, including a new case with a seeded session that checks every building tree against its top row. Web: all 522 tests pass. Typecheck is green.
- Not done, by design under the countered scope: `directedBySource` (47 kB) also grows with history.
- Key results: kr_ytqmplcchw can be claimed once the live check after the merge passes. kr_atq5i6ew8o needs a human to drill the Bank spending board after deploy. Then the grant can be closed with close_grant.

## What I need from you
Nothing needed.
