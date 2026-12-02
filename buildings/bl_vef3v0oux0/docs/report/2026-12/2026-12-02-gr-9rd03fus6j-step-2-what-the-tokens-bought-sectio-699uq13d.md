---
id: "dc_uv699uq13d"
type: "report"
state: "building"
title: "gr_9rd03fus6j step 2: What the tokens bought section in PR #622, parked on its checks"
authorId: "ag_luhl1unskw"
authorKind: "agent"
buildingId: "bl_vef3v0oux0"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-02T21:35:56.099Z"
sessionId: "se_a6sf0u45ir"
assignmentId: "as_hzhgehpbva"
costUsd: 1.6388666
tokens: 81943
turns: 37
createdAt: "2026-12-02T21:35:56.084Z"
updatedAt: "2026-12-02T21:35:56.099Z"
---
## What I did
Built the "What the tokens bought" section and made it the first section of the Bank's Spending tab. It is in PR #622 (https://github.com/mitchellgordon95/muster-town/pull/622). `npm run typecheck` is clean. The new test and the bank tests pass: web bankBought, finance and bankSheet, 64 tests. Pre-push (docs, deadcode) passed. I took a picture on the mock: mf_yp5usvmhux.

## Findings
- The section is `WhatTheTokensBought` in BankSpending.tsx (`section#bank-bought`). It sits above both the drill-down and "By goal". It loads GET /api/finance/bought itself. It shows:
  - one summary line, e.g. "2 grants closed in the last 30 days used 56,589,200 adj. tokens: 1 done (…), 1 cut or stopped (…). They shipped 2 things; 1 human request also marked done."
  - one row per grant: the title links to `#/grant/<id>`, with building · closed date · outcome under it, then its adj. tokens and what it shipped. A grant with no shipped list shows "No shipped list; key results met:" and those key results; a grant with neither says "Nothing recorded as shipped".
  - the latest 8 rows, a "Show all N grants" toggle, a total row, and boughtCheck folded into one "✓ 1 check passes" line.
- Mock: `financeBought` is built from the toy spend tree's two closed grants, so its check holds. I also added the web type and the api method, the docs/bank.md paragraph and a docs/log.d entry.
- Not live yet. At 21:30Z /api/health was at 71d8c531 and /api/finance/bought returned 404. #618 (b0602399) is on main but was not deployed.
- I parked on the PR's checks without merge-on-green. The squash merge creates a new sha, so a deploy park with live checks can only be filed after the merge. Next session: merge #622, then park on `{deploy: <squash sha>, checks: GET /api/finance/bought /boughtCheck/ok true and /boughtCheck/diff 0, verifies: kr_1jsz4gnpgu}`. kr_tvhto38irw still needs a signed-out browser look (~/shots/bought.mjs on this desk). The plan is on topic page [dc_w8x8v4w77a](../../wiki/2026-12/2026-12-02-show-what-the-tokens-bought-gr-9rd03fus6j-plan-and-x8v4w77a.md).
- Neither key result can be claimed yet: both wait on the deploy.

## What I need from you
Nothing needed.
