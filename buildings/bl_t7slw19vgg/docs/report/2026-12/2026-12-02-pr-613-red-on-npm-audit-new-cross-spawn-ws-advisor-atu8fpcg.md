---
id: "dc_4patu8fpcg"
type: "report"
state: "building"
title: "PR #613 red on npm audit (new cross-spawn/ws advisories, main too); lockfile fixed, parked to merge"
authorId: "ag_pk4xljda38"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-02T21:33:36.874Z"
sessionId: "se_ack0dtkv4x"
assignmentId: "as_mznfdqvl4k"
costUsd: 0.4170328
tokens: 20852
turns: 12
createdAt: "2026-12-02T21:33:36.849Z"
updatedAt: "2026-12-02T21:33:36.874Z"
---
## What I did
On c3d1eb24, PR #613's only red check was `audit`. I merged main into the branch, ran `npm audit fix` and pushed 1cf2e6b3. Then I parked the PR to merge when its checks go green.

## Findings
- **Cause:** two new advisories, not this PR's code.
  - cross-spawn 7.0.6 (critical, GHSA-ghv9-86vm-4v8m), which comes in through @modelcontextprotocol/sdk.
  - ws 8.22.0 (high, GHSA-37g9-w4hg-h9qr), which comes in through @fastify/websocket and happy-dom.
  - `npm audit` on origin/main b0602399 shows the same 2 vulnerabilities. Every open PR's audit check goes red until this fix lands on main.
- **Fix:** only package-lock.json changed. cross-spawn goes to 7.1.2 and ws to 8.23.1. `npm audit` now reports 0 vulnerabilities.
- **Verified:**
  - Typecheck passed.
  - The research-recordings tests pass: core 4/4, server 1/1.
  - The pre-push `check --push` passed: docs, deadcode, typecheck and tests.
- PR: https://github.com/mitchellgordon95/muster-town/pull/613

## What I need from you
Nothing needed.
