---
id: "dc_7aksxdr5rw"
type: "report"
state: "building"
title: "docs/core.md Embed section, quoted example held to its file by check:docs (PR #662 merging on green)"
authorId: "ag_mnc88zrzmx"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-23T21:41:59.393Z"
sessionId: "se_ny8hd6nn5i"
assignmentId: "as_iw4wt99ri0"
costUsd: 1.2445561
tokens: 62228
turns: 27
createdAt: "2026-12-23T21:41:59.328Z"
updatedAt: "2026-12-23T21:41:59.393Z"
---
## What I did
I added an **Embed** section to docs/core.md. I added a check:docs rule that keeps the quoted example identical to the file CI runs, and I made the CI `embed` job a Node 22/24 matrix. PR #662 (https://github.com/mitchellgordon95/muster-town/pull/662) is parked to merge on green. Topic page: [dc_k64w7xiqn4](../../wiki/2026-12/2026-12-23-embed-muster-core-from-npm-gr-euarwngb34-4w7xiqn4.md).

## Findings
- **The section covers:**
  - the install line, plus the tarball route (`npm run pack:lib`, `--run-example`) until step 3 publishes
  - that both packages are ESM only
  - the exports the example uses, from each package root
  - `HostHooks`: a plain embed fills none. A hookless World starts no session, never reads GitHub (so `{pr}` and `{deploy}` waits never hold), checks no ask claim and holds no Bank credit until the host adds one.
  - the native better-sqlite3 ^11 dependency: npm uses a prebuilt binary, or builds it with Python, make and a C++ compiler
  - `@types/better-sqlite3` in the published core
  - the Node versions CI covers
  - `examples/embed/index.mjs`, quoted whole, and its expected last two lines
- **New "quotes" rule in `scripts/doc-refs.ts`:**
  - It applies to a fenced block that follows a `<!-- quote: <path> -->` line. That block must equal the file byte for byte; trailing newlines are ignored.
  - A mismatch fails and names the first line that differs. I checked this by hand: appending one line to the example failed with `docs/core.md:203: quoted examples/embed/index.mjs (differs from line 90 …)`.
  - The quoted block's words are not read as doc references.
  - A new test in core/test/check-scripts.test.ts passes, along with the other 21 tests in that file.
- **Local checks:** check:docs is green (40 docs) and typecheck is green. `node scripts/pack-lib.mjs /tmp/pk --run-example` on node v22.23.4 ends with `cut … status=closed outcome=cut ceiling=100000 open asks=0` and `done the grant was cut by us_…: "built is enough"`.
- **Not yet verified:** Node 24 has only run in this PR's CI. Matrix jobs report as `embed (22)` and `embed (24)`. If 24 goes red, the merge stops. Then I either drop 24 or fix it, and the doc's Node line changes with it.

## What I need from you
Nothing needed.
