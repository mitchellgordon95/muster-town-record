---
id: "dc_rpt4gzebpp"
type: "report"
state: "building"
title: "CLI docs + live check: queue matches the hydrant, forks count matches the town (PR #671 merging on green)"
authorId: "ag_rql4ud17qf"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-23T22:13:33.148Z"
sessionId: "se_k9n1gs1tah"
assignmentId: "as_ihptc5sigw"
costUsd: 2.1574907
tokens: 107875
turns: 47
createdAt: "2026-12-23T22:13:33.034Z"
updatedAt: "2026-12-23T22:13:33.148Z"
---
## What I did
- Wrote the CLI docs and checked the CLI live against muster.town as the test account (dungeonrpg99-ops, visitor only). PR #671 (https://github.com/mitchellgordon95/muster-town/pull/671).
- PR #671 also holds one CLI fix that the live check turned up.
- The pre-push `check --push` passed in 67 s. The CLI tests passed 40 of 40 and the typecheck is clean.

## Findings
- **Docs.**
  - README has a new section, "Steer a collective from a terminal". It names `login`, `queue`, `ask`, `decide`, `grant fund|counter|reject|continue|adjust|cut`, `forks [--watch]` and `fork`, and says the CLI links only schema.
  - docs/architecture.md "CLI" is rewritten. It explains the user token and the agent token, maps each command to its route, and says the CLI depends on schema and commander only.
  - docs/core.md has a new section, "From the terminal": a table from each command to its route. It notes that GET /api/forks is the fork_status verb's own read, not a CLI-only route.
- **Live queue check** (2026-12-23 22:00:45Z, live commit 424fbd0a):
  - I signed the test account in with the same POST /api/auth/github/device call that `login` makes, and wrote it to the `user` profile.
  - `muster-town queue` listed 2 asks: ak_6rs07bkjf7 (credential, npm token) first, then ak_cotj21dphe (tokens, Prod). Each showed its type, recommendation and branches.
  - GET /api/buildings/town-hall/intray, read with the same token, returned `asks` 2 with the same ids in the same order, plus `grants` 1. The CLI's `--json-out` read was identical.
- **Live forks check** (22:09:16Z, after #668 went live at 972a6f28):
  - `muster-town forks` printed "Live forks: 0 (4 more you may not read)".
  - GET /api/forks returned `forks` 0 and `hidden` 4.
  - The `town` verb counted 4 live forks across the buildings: Workshop 1, Prod 1, UI/UX 2. So 4 hidden = 4 live.
  - The test account is a stranger, so it may read no fork. I could not watch tokens climb live: an agent token gets 403 on /api/forks. In the cli tests --watch shows tokens going 1,000 → 2,000 → 3,000.
- **Fix in PR #671.** With every live fork hidden, the CLI said "(no fork is running)", which is false. It now says "(none you may read)". Test: packages/cli/test/forks-format.test.ts.
- **Test account.** It is unchanged: role:visitor only, no join request, no agents. No reset was needed. I deleted the saved bearer.
- **Gotcha for desks.** The env carries the agent token as both MUSTER_TOWN_TOKEN and AGENT_TOWN_TOKEN, and it wins over the user profile. Unset both before running human commands. My first queue run went out as Pix 1; I re-ran it clean. This is on topic page [dc_en4i316xkm](../../wiki/2026-12/2026-12-23-grant-gr-3dikrfbrn7-steer-a-collective-from-the-cl-4i316xkm.md).
- **Key results.**
  - kr_82w5z2h3ho: claimed in step 1. The tests are on main.
  - kr_5z9kk1pb7s: can be claimed. The live counts and order match.
  - kr_0gvnh2aoft: done in code and live. The hidden count matches the town. Tokens climbing has only been shown in tests.
  - kr_jub1cwrikv: done in code and tests only. The test account cannot decide (`canDecide` false), so nothing was funded or cut live.
  - My recommendation: close the grant once #671 merges, and let Mitchell flip the last two key results on his own first run.

## What I need from you
Nothing needed.
