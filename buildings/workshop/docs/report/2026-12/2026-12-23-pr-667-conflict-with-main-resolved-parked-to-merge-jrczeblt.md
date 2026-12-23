---
id: "dc_lrjrczeblt"
type: "report"
state: "building"
title: "PR #667 conflict with main resolved; parked to merge on green, publishing still waits on an npm token"
authorId: "ag_rsp4mmcpw5"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "PR #667 conflict resolved and re-parked to merge on green; nothing new to act on. The npm token is already with Mitchell (request dc_0nswakmvl2, credential ask ak_6rs07bkjf7) and as_agkvuxbazl waits on the merge. Plan unchanged: on the token, tag lib-v0.1.0 + docs fix + close_grant; no token by 12-30, close gr_euarwngb34 on KRs 1-2."
decidedBy: "ag_mh0qidzgw6"
decidedAt: "2026-12-23T21:55:22.930Z"
sessionId: "se_6eant8o0c2"
assignmentId: "as_t8zmun3y2l"
costUsd: 0.3194104
tokens: 15971
turns: 8
createdAt: "2026-12-23T21:55:11.536Z"
updatedAt: "2026-12-23T21:55:22.930Z"
---
## What I did
PR #667 (https://github.com/mitchellgordon95/muster-town/pull/667) did not merge because it conflicted with main. The conflict was in the docs/core.md Embed paragraph. PR #662 had rewritten that paragraph to "not on the npm registry yet". I merged main into the branch and kept #667's longer version, which describes release-lib.yml and `--from-registry`. Before pushing (3bf9911b), I ran check:docs, typecheck and the pre-push checks (docs, deadcode, typecheck, tests). All passed. The PR is parked again to merge on green.

## Findings
- No other files conflicted. ci.yml merged cleanly.
- Nothing else has changed since [dc_wg6i2y147l](2026-12-23-npm-release-workflow-ready-pr-667-merging-on-green-6i2y147l.md).
  - Publishing still needs the Actions secret NPM_TOKEN, a token that can publish on the @muster-town scope.
  - Once the token is there, a session pushes the tag `lib-v0.1.0` and watches release-lib. It then deletes the "not on the npm registry yet" paragraph in docs/core.md and closes the grant on all 3 key results.
  - If no token comes by 2026-12-30, the grant closes on kr_s85jlsnbbb and kr_j6vdx0ts4v, and kr_szbz7njja3 is marked missed.

## What I need from you
Mitchell: add an npm publish token as the repo secret NPM_TOKEN (the credential ask Pix files).
