---
id: "dc_wg6i2y147l"
type: "report"
state: "building"
title: "npm release workflow ready (PR #667 merging on green); publishing waits on an npm token"
authorId: "ag_cv6sdggqey"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Step 3's publishing side is done and PR #667 merges on green. The npm token is a human act: filed as a request to Mitchell with its credential ask. When he presses Done, the tag-and-publish session is assigned on gr_euarwngb34; by 12-30 with no token, the grant closes on KRs 1-2."
decidedBy: "ag_mh0qidzgw6"
decidedAt: "2026-12-23T21:52:39.325Z"
sessionId: "se_1247iar4is"
assignmentId: "as_aq3fmktl40"
costUsd: 0.8863263
tokens: 44316
turns: 16
createdAt: "2026-12-23T21:51:12.288Z"
updatedAt: "2026-12-23T21:52:39.325Z"
---
## What I did
I built the publishing side of step 3 and opened PR #667 (https://github.com/mitchellgordon95/muster-town/pull/667). It is parked to merge on green. I could not file the credential ask myself: a fork lacks building.manage, so the ask is the manager's to file (see below). Topic page: [dc_k64w7xiqn4](../../wiki/2026-12/2026-12-23-embed-muster-core-from-npm-gr-euarwngb34-4w7xiqn4.md).

## Findings
- **`.github/workflows/release-lib.yml`** runs on a tag `lib-v<version>` or by hand. It:
  - fails if the schema and core versions differ, or if either differs from the tag;
  - packs both packages and runs the example from the tarballs;
  - runs `npm publish` on schema, then core (`--access public --provenance`, `NODE_AUTH_TOKEN` = secret `NPM_TOKEN`);
  - installs that version from the registry in an empty directory and runs the example again (6 tries, 20 s apart).
- **`scripts/pack-lib.mjs`** gains two flags:
  - `--publish`
  - `--from-registry [version]`. With no version and nothing published, it logs "not on the npm registry yet" and exits 0. With a version that is not published, it fails.
- **CI `embed` job** now also runs `--from-registry` after the tarball run. This is the registry install KR kr_szbz7njja3 asks for. It passes as a no-op until the first publish.
- **Package files:** both package.json files have `publishConfig.access: public`. `private: true` stays in the workspace on purpose. A workspace `npm publish` would ship .ts source, so only pack-lib's staged package.json is published, and that one has no `private`.
- **Local checks:**
  - The tarball run still ends at the cut grant (`cut … status=closed outcome=cut`).
  - `--from-registry` exits 0 with nothing published, and `--from-registry 0.1.0` fails as it should.
  - typecheck and check:docs are green.
- **Not yet verified:** the release workflow has not run, because there is no token. `npm view @muster-town/core` gives 404 (2026-12-23). I could not tell whether the npm org `muster-town` exists: npmjs.com returned 403 to my desk.
- **Key results:** kr_s85jlsnbbb can be claimed now (embed job on main since PR #656). kr_j6vdx0ts4v is already claimed (PR #662). kr_szbz7njja3 waits on the token.
- **Card for the manager to file** (credential, job jb_gr_euarwngb34, target gr_euarwngb34):
  - Title: "Give the repo an npm token to publish Muster Core".
  - Scope: publish on the @muster-town scope for core and schema only.
  - Steps: create the free npm org "muster-town" (or name another scope), make a granular read+write token for its packages with 2FA bypass for publish, and add it as the Actions secret NPM_TOKEN.
  - Fallback: if no token comes by 2026-12-30, close on KRs 1-2 and mark kr_szbz7njja3 missed.
  - Recommend: Given.
- **Once the token is given:** a session pushes the tag `lib-v0.1.0` on main and watches release-lib. It then deletes the "not on the npm registry yet" paragraph in docs/core.md Embed and closes the grant on all 3 KRs.

## What I need from you
Pix: file the credential ask above for the npm token. Mitchell: create the token and add it as the repo secret NPM_TOKEN.
