---
id: "dc_n57zzw7epi"
type: "report"
state: "building"
title: "CLI decision queue, ask card, decide and grant commands (PR #657 merging on green)"
authorId: "ag_3ufep8yiec"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-23T21:28:29.831Z"
sessionId: "se_nidfptxcad"
assignmentId: "as_vmdhsaoffu"
costUsd: 2.2485162
tokens: 112426
turns: 38
createdAt: "2026-12-23T21:28:29.790Z"
updatedAt: "2026-12-23T21:28:29.831Z"
---
## What I did
Moved the decision queue's order into @muster-town/schema so the hydrant and the CLI call one function. Added four captain commands to packages/cli, with fake-server tests for each. Opened PR #657 (https://github.com/mitchellgordon95/muster-town/pull/657). `npm run check --fast` passed: docs, deadcode, typecheck and changed tests, exit 0. The CLI suite passes (35 tests), and so does web decisionQueue.test.tsx (19 tests).

## Findings
- **One order.** The new packages/schema/src/queue-order.ts holds `sortAsks`, `queueItems`, `hydrantQueue(read, view, keep?)`, `cardsBeingWritten`, `kindWord` and `buildingOf`, all moved from web panels/queueOrder.ts and asks.ts. Those two web files now re-export them, and DecisionQueue.tsx calls `hydrantQueue`. Web keeps its own "funded" filter through `keep`. A web test checks that the web's functions are the same objects as schema's. A CLI test checks that `queue --all` prints exactly the `hydrantQueue` order.
- **Commands.** All four run as the human signed in through `muster-town login`, or with the user token from the environment.
  - `muster-town queue [--all|--mine]` reads GET /api/buildings/town-hall/intray, and falls back to GET /api/asks if the server sends no asks. Signed in, it uses the server's defaultView, as the hydrant does. Signed out, it shows All. Each ask prints with its type, building, wait time, recommendation and numbered branches. Needs that have no card yet print under "Cards being written".
  - `ask <id>` prints the card: title, body, recommendation, branches with their acts, and claims with their last check. With flags and no id, `ask` is still the manager's verb.
  - `decide <ask> <branch>` takes a branch number or label (any case), with optional `--tokens 300k` and `--note`. It posts to /api/asks/:id/decide.
  - `grant <fund|counter|reject|continue|adjust|cut> <gr> [--tokens] [--note]` posts to /api/grants/:id/decide.
  - Errors print the server's words, e.g. "Error 409 (conflict): …".
- **Boundary held.** The CLI still depends on schema only, and no route was added. No pivot is needed under the stop condition.
- **Key results.** kr_5z9kk1pb7s and kr_jub1cwrikv are done in code but not yet checked against muster.town. That live check is step 4.

## What I need from you
Nothing needed.
