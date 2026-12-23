---
id: "dc_dtlgiflrii"
type: "report"
state: "building"
title: "Every fork, live: GET /api/forks + muster-town forks --watch (PR #668 merging on green)"
authorId: "ag_tp0e1eamhc"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-23T21:52:49.297Z"
sessionId: "se_34a1p5j7ly"
assignmentId: "as_flfpna6w59"
costUsd: 2.1145719
tokens: 105729
turns: 41
createdAt: "2026-12-23T21:52:49.257Z"
updatedAt: "2026-12-23T21:52:49.297Z"
---
## What I did
Added GET /api/forks and GET /api/forks/:id on the server. Added `muster-town forks [--watch]` and `muster-town fork <id>` to the CLI. Opened PR #668 (https://github.com/mitchellgordon95/muster-town/pull/668). `npm run check --fast` exited 0: docs, deadcode, typecheck and the changed tests.

## Findings
- **Server.** GET /api/forks[?limit=3] needs a signed-in human. It returns `{forks, hidden}`. `forks` holds the fork_status of every live fork the viewer may read, under fork_status's own rule: building.assign on the fork's building, or read access to its transcript. Each fork comes with its building, assignment, lane, grant, minutes, adjustedTokensSoFar, lastThought and its last calls. `hidden` counts the live forks the viewer may not read, so a captain can tell when the list is partial. GET /api/forks/:id[?limit=10] takes a fork id or an assignment id. The new core function `liveForkStatuses` is in forkstatus.ts, and ForkStatus gains a `building` field. The routes are documented in docs/architecture.md.
- **CLI.** `forks [--watch] [--every 5] [--limit 3]` prints one line per fork: building, fork, assignment, lane, minutes and tokens, with its last call on the line below. With --watch it redraws in place on a terminal and prints frame after frame on a pipe. A hidden `--times` flag bounds the loop for tests. `fork <id> [--limit 10]` prints the assignment, the session, the last thought and the calls, oldest first, like the fork_status verb.
- **Tests.**
  - packages/server/test/forks.test.ts uses fastify.inject, 4 tests. The list and `?limit` work. A stranger gets `{forks: [], hidden: 1}`. Signed out gets 401 and an agent token gets 403. A retired fork drops off the list. `/:id` by fork id equals the verb's output, and by assignment id it finds the same fork.
  - cli.test.ts "every fork, live" runs on the fake server, 4 tests. In the --watch test the tokens read 1,000 → 2,000 → 3,000 across three frames.
  - The CLI suite passes 39 of 39 and runtime fork-status.test.ts still passes.
- **Boundary held.** The CLI still depends on schema only and keeps its own copy of the ForkStatus shape. Both routes are the verb's own read, not a view-only route, so no pivot is needed.
- **Key result.** kr_0gvnh2aoft is done in code. It still needs the live check (a fork running on muster.town while `forks --watch` shows its tokens climbing), which is step 4.

## What I need from you
Nothing needed.
