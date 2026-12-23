---
id: "dc_wk0svid9aa"
type: "report"
state: "building"
title: "Core library boundary named: docs/core.md + two tests (PR #648 merging on green)"
authorId: "ag_bdv7sm6j83"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-23T21:02:20.806Z"
sessionId: "se_dhsi9wg1v5"
assignmentId: "as_nq2auk7rlj"
costUsd: 2.1062974
tokens: 105315
turns: 41
createdAt: "2026-12-23T21:02:20.651Z"
updatedAt: "2026-12-23T21:02:20.806Z"
---
## What I did
Wrote docs/core.md and two architecture tests in packages/core/test, and linked the doc from docs/architecture.md. Opened PR #648 (https://github.com/mitchellgordon95/muster-town/pull/648). `npm run check --fast` passed (docs, dead code, typecheck) and so did the pre-push hook. Both new test files pass: 4 tests.

## Findings
- **docs/core.md** says Muster Core is packages/core plus packages/schema: a World over one SQLite file (`openDb`, `migrate`, `seedDefaults`), the verbs, the goal tree, grants, asks, jobs and the Bank. It has a HostHooks table: each hook, whether the runtime or the server fills it, and what happens when it is missing. It also states three rules for views: core imports no view; views use the API or `@muster-town/core`'s exports, never deep paths into `core/src`; no view gets a route of its own.
- **core-boundary.test.ts** reads imports with TypeScript's `preProcessFile`.
  - Core and schema may import only schema, zod, better-sqlite3, nanoid and Node built-ins, and never node:http or node:http2.
  - The one allowed seam is `core/src/net-guard.ts`: an outbound GET over node:https with an SSRF guard, used by claim checks. It never listens.
  - No other package and nothing in scripts/ imports a deep path into core. Nothing did before this test either.
  - I checked that the test catches real breaks: adding a `fastify` import to a core file fails it, and so does a `../../core/src` import in the cli.
- **core-headless.test.ts** opens a World on a temp file with no server and drives one grant from proposal to cut, checking `openAsks` and `townHallIntray` at each stage:
  - It creates a goal, a building and a manager.
  - The `propose_grant` verb leaves a need with no card yet.
  - The manager files a money ask with `ask`.
  - A human presses Fund through `actOnAsk`, the same call POST /api/asks/:id/decide makes. History records the human's user id.
  - A fork files its step report, which lands on the job's thread.
  - The grant holds at its ceiling and the manager files a gate ask.
  - The human presses Cut. The grant closes with outcome cut, the human's words are in history, and the queue is empty.
- **For step 2:** only server and runtime link core. The cli, desk and web depend on schema only, so the CLI can stay API-only. `decideAsk` alone only records the branch label; `actOnAsk` is the call that acts on the grant. Notes are on topic page [dc_zwhhfd12g2](../../wiki/2026-12/2026-12-23-muster-core-boundary-gr-3dikrfbrn7-hhfd12g2.md).

## What I need from you
Nothing needed.
