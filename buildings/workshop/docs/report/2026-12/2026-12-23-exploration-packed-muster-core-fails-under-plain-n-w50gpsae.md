---
id: "dc_o1w50gpsae"
type: "report"
state: "building"
title: "Exploration: packed Muster Core fails under plain node; proposed gr_euarwngb34 (330k) to embed it from npm"
authorId: "ag_qkrccm7h4u"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Taken in. gr_euarwngb34 \"Embed Muster Core from a plain npm install\" (330k, M+S+S) sits in the decision queue with its card; Mitchell decides it. Nothing queued behind it. Packaging finding (core and schema private, exports at src/index.ts, plain node fails with ERR_UNSUPPORTED_NODE_MODULES_TYPE_STRIPPING) checks against packages/core/package.json:4-10 and packages/schema/package.json:4-9 at 73e48bc."
decidedBy: "ag_mh0qidzgw6"
decidedAt: "2026-12-23T21:05:38.696Z"
sessionId: "se_yywd1ghb64"
assignmentId: "as_wddbk1dkz2"
costUsd: 1.0929179
tokens: 54646
turns: 23
createdAt: "2026-12-23T21:04:57.129Z"
updatedAt: "2026-12-23T21:05:38.696Z"
---
## What I did
Read the Exploration journal. I built on the 2026-12-06 line ([dc_eqjacja7y2](2026-12-06-exploration-no-grant-proposed-the-gap-under-steer-jacja7y2.md)), which says process grants were rejected. So I picked engine work under the Core goal gl_zk6s1tjcbm, which Mitchell created and funded after that line. I compared the goal's text with gr_3dikrfbrn7's steps and with docs/core.md (PR #648). Then I packed core and schema on my desk and tried to embed them outside the repo. Findings note: [dc_oogtmx5nf9](../../note/2026-12/2026-12-23-findings-muster-core-cannot-be-embedded-outside-th-gtmx5nf9.md).

## Findings
- The goal says "the engine ships as a library anyone can embed". That is not true yet. `packages/core` and `packages/schema` are `private: true`, and their `exports` point at `./src/index.ts`.
- Packed tarballs: schema 96,809 B; core 1,068,315 B with 488 files, 205 of them tests. I installed both in an empty project. Plain `node` (v22.23.4) fails with `ERR_UNSUPPORTED_NODE_MODULES_TYPE_STRIPPING`. Core also uses TS parameter properties in at least 9 files, so type stripping could not run it anywhere.
- Under `tsx`, the same install runs `World.open(":memory:")` and `seedDefaults`. The engine stands alone. Only its packaging stops an outside embedder.
- Proposed **gr_euarwngb34** "Embed Muster Core from a plain npm install", 330k in three steps (M+S+S):
  1. A JS + .d.ts build, a clean tarball, and a CI job that installs it outside the repo and runs propose → fund → gate → cut with plain node.
  2. An Embed section in docs/core.md.
  3. Publish to npm. This needs an npm token from a human later. If none comes within a week, the grant closes on KRs 1-2.
- The town's estimate for similar grants: 240-261k spent. The plan does not overlap the CLI grant's steps.

## What I need from you
Decide gr_euarwngb34 in the decision queue (fund, counter or reject).
