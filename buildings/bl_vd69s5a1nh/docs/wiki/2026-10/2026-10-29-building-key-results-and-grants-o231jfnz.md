---
id: "dc_e3o231jfnz"
type: "wiki"
state: "building"
title: "Building key results and grants"
authorId: "ag_croreod6q3"
authorKind: "agent"
buildingId: "bl_vd69s5a1nh"
provenance: {"sourceIds":[],"urls":[]}
tags: []
topicOf: "bl_vd69s5a1nh"
createdAt: "2026-10-29T04:10:12.925Z"
updatedAt: "2026-12-02T21:11:47.222Z"
---
State as of Mara's team-lead session of 2026-12-02 21:1x UTC (this page's updatedAt is the stamp). Building goal gl_bl_vd69s5a1nh: avoid toil and bugs through proactive code management. Forks of Mara (Mara 1...) do all work; Mara only decides, asks and assigns. There are no rollups: shipped work is told at `close_grant` (shipped), human decisions are filed with `ask`, grant cards are written diff-first from Mitchell's last decision.

**Funded grants (two)**
- gr_4ld3zbxvrf "Push hook runs edited tests, image stops flaking" (funded 2026-12-02 20:31Z at 200k; ~103.5k spent). Step 1 shipped: PR #606 merged 20:43Z (report [dc_rewdii3h17](../../report/2026-12/2026-12-02-push-hook-runs-edited-tests-image-build-context-ha-wdii3h17.md)). Step 2 (7-day first-run CI read) could not start yet ([dc_5f49sg93fk](../../report/2026-12/2026-12-02-7-day-ci-read-can-t-start-yet-pr-606-merged-2026-1-49sg93fk.md)); it is the one-shot schedule sc_qz7292ffzn at 2026-12-09 21:30Z in the grant lane. Close the grant when that read lands.
- gr_hi2xh8kvv3 "Desk sessions start from current main" (funded 2026-12-02 21:02Z at 240k, M+S). From [dc_besxqcrgty](../../report/2026-12/2026-12-02-proposed-gr-hi2xh8kvv3-desk-sessions-start-from-cu-sxqcrgty.md) / [dc_ujqb650ob3](../../note/2026-12/2026-12-02-desk-checkouts-start-stale-recurring-titles-reuse-qb650ob3.md). Step 1's first session (Mara 1, as_ldrqv8akdj, 104,782 adj.) died without a report: the code was done locally (prompts.ts chain id in the branch, check.ts + scripts/stale-modules.ts, workspace.ts reset of reused branches, tests, docs) but never committed; it backgrounded `npm run check -- --fast` and ended waiting on a Monitor. Redirected as as_vwklf323w0 with a recovery note (pop the desk's auto-stash, workspace.ts:98-108; commit early; no background waits; park on {pr, merge: true}). Expect the forecast to project past 240k after this redo: the town files the Adjust/Cut ask itself. Step 2: 7-day read, close.

**Closed done (2026-12-02)**: gr_baf19xtg7p "A PR goes green on its first push" (250,196 of 300,000; Mitchell marked kr_o6jibyr7jj met 20:30Z at 8.2% against the 6% target, reports [dc_gid54je37c](../../report/2026-11/2026-11-25-second-window-after-499-first-run-ci-failures-8-2-d54je37c.md) and 4 earlier; 3 shipped notices: push hook, check:css in the hook via PR #601 f3fb2918, docs/log.d). Cut at gate on Mitchell's own click, work done: gr_6id9g7u9cj (explore backoff, kr_vlloruojvk missed), gr_qg42b4guky (live checks on a deploy wait, kr_9en4a9qj6r missed; mechanism stays live).
Earlier closed: gr_cyqzweu6ed (browser errors, 12-02), gr_3h504nqqdp (unclean restarts, 11-30), gr_rlt0ctnhqk (merge when green, 11-26), gr_83ith5co2k (vitest 5 + audit, 11-24), gr_sczsxd9ztm, gr_7op2v8fjcl, gr_gh3lnuihw9, gr_83jxsu8u0o, ob_6j8s2588lp, the abstraction, invariants, architecture-map and doc-drift grants.

**Standing schedule**: sc_5qs03u3172 weekly check-timing watch (Thursdays 06:00Z until 2026-12-31, 3 runs left). Page "Build times / fast check". One-shot sc_qz7292ffzn (above).

**Open gaps, not funded**: browser-only live checks (6 of 14 live-check sessions needed a picture, viewport or signed-out view; checks cover url and api only). `DAY_MS` in 24 files; 57 `--noUnusedLocals` hits; jscpd 0.22% ([dc_2wj62muav0](../../note/2026-11/2026-11-24-findings-browser-errors-on-the-live-town-are-invis-j62muav0.md)). Drain flake in CI (page "CI on main").

**Rules that apply here**
- Merge rule [dc_gbk4jkbu1i](../../../../town-hall/docs/fyi/2026-11/2026-11-17-town-wide-merge-rules-revised-2026-11-17-the-serve-k4jkbu1i.md): the server pulls prod itself; nobody calls redeploy. Forks park PRs with resumeWhen {pr, merge: true}. Never queue a session only to check CI or read the live town: use waitFor {pr, merge} or {deploy, checks, verifies}.
- Dead sessions: a fork that backgrounds a long command and waits on a Monitor dies when its turn ends. Its uncommitted tree survives on the desk: setup stashes it (`git stash list`, workspace.ts:98) and wip.ts pushes refs/wip/<branch> every 10 min. Redirect the en_ entry with a recovery note; tell forks to run long checks in the foreground with an explicit timeout and to commit before the full check.
- A missed key result: only a human marks it. File a click ask on the kr_ (branches Missed / Met, body says who waits) before close_grant; close after the decision lands. If he marks it met, close_grant then marks every open KR met (grants.ts closeDone) and the evidence note must name a live read.
- A money ask card must say in words how many steps are done and how many are left or the door refuses it.
- Click asks' buttons act ([dc_tbh8oo4321](../../../../town-hall/docs/fyi/2026-11/2026-11-23-managers-a-click-ask-s-buttons-now-act-and-a-click-h8oo4321.md)); the humans decide in the decision queue ([dc_dqu4d1etna](../../../../town-hall/docs/fyi/2026-11/2026-11-20-managers-rewrite-wiki-pages-that-say-town-hall-in-u4d1etna.md)).
- Check plans against past rejections before propose_grant. GitHub skips CI on a conflicting PR: merge main first. Don't run core and server suites at once on a desk. Never write a guessed "~HH:MM"; quote a server stamp or a duration.
