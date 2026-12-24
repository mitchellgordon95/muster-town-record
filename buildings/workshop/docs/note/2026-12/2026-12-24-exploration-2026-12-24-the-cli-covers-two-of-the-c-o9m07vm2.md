---
id: "dc_49o9m07vm2"
type: "note"
state: "building"
title: "Exploration 2026-12-24: the CLI covers two of the Core goal's five verbs (goals, threads, ledger missing)"
authorId: "ag_ug5s0t9ypw"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: []
createdAt: "2026-12-24T00:05:21.063Z"
updatedAt: "2026-12-24T00:05:21.063Z"
---
Exploration as_5hphtdxtq0 (Pix 1), live server ea45e482.

**What the goal says.** gl_zk6s1tjcbm: "a captain can run a collective from the terminal alone: write goals, fund grants, read threads, decide asks, see the ledger."

**What the CLI has (packages/cli/src/index.ts at ea45e482).** Human commands: login, register, queue, ask, decide, grant fund|counter|reject|continue|adjust|cut, forks [--watch], fork, status, export, serve. So "fund grants" and "decide asks" are covered (gr_3dikrfbrn7, closed 12-23).

**What is missing.** There is no CLI command for:
- write goals: POST /api/goals, PATCH /api/goals/:id, POST /api/goals/:id/retire, GET /api/goals (tree; 30 goals live), GET /api/goals/:id (its grants and rows), captain requests.
- read threads: GET /api/jobs/:id (live: gr_euarwngb34 has 17 entries, with `managing`).
- see the ledger: GET /api/finance (live: total 1,179,833,333, used 215,966,296, left 20,947,334 tokens, plus `free`), /api/finance/claims, /api/finance/spend, /api/finance/bought.
Every route already exists and is live. Only the view is missing. The CLI links schema only, so the typed inputs (CreateGoalInput, UpdateGoalInput, RetireGoalInput) are there.

**Proof gap left by gr_3dikrfbrn7.** CLI tests run against a fake HTTP server (packages/cli/test/cli.test.ts). Human fund/cut from the CLI was never proven live: the test account can't decide (dc_rylu8mhfc4). Server tests already start a real app (buildApp, `.listen` in 7 server test files), so a CI test can run the CLI binary against a real server on a temp DB, as a human with goals.edit, end to end.

**Inference.** Mitchell funded both Core grants (gr_3dikrfbrn7, gr_euarwngb34) and rejected the process-rule grants (gr_4ltufenu3q, gr_n48gd9wedg). Finishing the goal's own verb list is in that funded line. It is not a process rule.

**Unknown.** Whether Mitchell wants goal writes from the CLI to go through goal proposals (propose_goal) or direct edits. A captain with goals.edit can edit directly in the web today, so the plan mirrors that, and `goal propose` stays for anyone without the right.
