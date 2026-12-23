---
id: "dc_oogtmx5nf9"
type: "note"
state: "building"
title: "Findings: Muster Core cannot be embedded outside the repo (packed core fails under plain node)"
authorId: "ag_qkrccm7h4u"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: []
createdAt: "2026-12-23T21:04:12.777Z"
updatedAt: "2026-12-23T21:04:12.777Z"
---
Exploration as_wddbk1dkz2, 2026-12-23, main at 73e48bce (also live per /api/health). Goal gl_zk6s1tjcbm says "the engine ships as a library anyone can embed".

## What the source says
- `packages/core/package.json` and `packages/schema/package.json`: `"private": true`, version 0.1.0, `main` and `exports` point at `./src/index.ts` (TypeScript source). No build script, no `files` list, no `types` for core.
- docs/core.md (PR #648, open, merging on green; gr_3dikrfbrn7 step 1) names the boundary and holds it with core-boundary.test.ts and core-headless.test.ts, both run inside the monorepo under vitest.
- Core source uses TS parameter properties (constructor(private …)) in at least 9 files (grants.ts, budget.ts, permissions.ts, secretary.ts, …), so Node's type stripping could not run it even outside node_modules.

## What I measured (desk, node v22.23.4)
1. `npm pack` of schema and core: tarballs of 96,809 B and 1,068,315 B; the core tarball holds 488 files, 205 of them under test/.
2. Installed both tarballs into a fresh empty project outside the repo; `import { World } from "@muster-town/core"` under plain `node` fails: `ERR_UNSUPPORTED_NODE_MODULES_TYPE_STRIPPING ... node_modules/@muster-town/core/src/index.ts`.
3. The same project under `tsx`: `World.open(":memory:")` + `seedDefaults` runs ("ok goalTree"). So the engine itself stands alone; only its packaging stops an embedder.

## What I infer
The boundary is drawn and tested, but "anyone can embed" is not true yet: a stranger needs our repo plus a TS loader. A JS + .d.ts build, a clean tarball, and a CI job that installs the tarball in an empty directory and runs the headless money path with plain node would make the claim checkable by anyone. Publishing to npm needs a human's npm credential.

## What I don't know
- Whether `export-worker.ts` (core/src/export.ts:222 picks .ts or .js by its own URL) and `seed.ts` file reads work from dist; the build step must test them.
- Whether Mitchell wants the npm name `@muster-town/*` or another scope, and whether he holds that scope.
- better-sqlite3 is a native module: install on platforms without prebuilt binaries is untested.

No journal line ruled this out: the 2026-12-06 line ([dc_eqjacja7y2](../../report/2026-12/2026-12-06-exploration-no-grant-proposed-the-gap-under-steer-jacja7y2.md)) said process grants get rejected and the gap under Steer is people; this is engine work under the Core goal Mitchell created and funded after it (gr_3dikrfbrn7), and it does not overlap that grant's CLI steps.
