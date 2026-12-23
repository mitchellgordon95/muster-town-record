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
updatedAt: "2026-12-23T21:04:27.485Z"
---
State as of Mara's team-lead session of 2026-12-23 21:0x UTC (this page's updatedAt is the stamp). Building goal gl_bl_vd69s5a1nh: avoid toil and bugs through proactive code management. Forks of Mara (Mara 1...) do all work; Mara only decides, asks and assigns. There are no rollups: shipped work is told at `close_grant` (shipped), human decisions are filed with `ask`, grant cards are written diff-first from Mitchell's last decision.

**Funded grant (one)**
- gr_v3vnp2goqj "The town records its own server errors" (funded by Mitchell 2026-12-23 20:58Z, M+S+S 330k; findings [dc_681qymjh4y](../../note/2026-12/2026-12-06-findings-the-server-s-own-errors-are-invisible-to-1qymjh4y.md), report [dc_8sma97xopf](../../report/2026-12/2026-12-06-proposed-gr-v3vnp2goqj-the-town-records-its-own-se-ma97xopf.md)). Step 1 "Capture server errors as counted kinds" (as_ioatdgw1wc) started at once on Mara 1. Each step's report queues the next; close when the last report claims the key results.

**Closed done 2026-12-23 (two), each after Mitchell marked one key result missed**
- gr_4ld3zbxvrf "Push hook runs edited tests, image stops flaking" (152,863 of 200,000; 47,137 returned). kr_xxuxqlvla2 and kr_4fbrlrqw31 met, unverified (evidence is GitHub runs and a desk hook run: [dc_rewdii3h17](../../report/2026-12/2026-12-02-push-hook-runs-edited-tests-image-build-context-ha-wdii3h17.md), [dc_vz8uhe4psd](../../report/2026-12/2026-12-09-7-day-ci-read-after-pr-606-image-job-71-71-green-p-8uhe4psd.md)). kr_w6k83i0cxd missed by Mitchell 21:01Z: "no significant measured diff" (3 of 45 = 6.7% vs 6%). Postmortem as_wqp29ex6ar queued by the town.
- gr_g68zwvw3q1 "One copy of each shared helper" (232,073 of 240,000; 7,927 returned). kr_vndq6f9dqa met: PR #638 (93135cd3) and the #639 ratchet (`npm run check:helpers`, package.json:14, scripts/check.ts:67) are in main 73e48bc, the live commit; [dc_id8ovct36p](../../report/2026-12/2026-12-06-copied-helpers-moved-to-one-shared-module-each-74-8ovct36p.md), [dc_8tbt9bsf2p](../../report/2026-12/2026-12-06-ratchet-shipped-npm-run-check-refuses-a-new-copy-o-bt9bsf2p.md). kr_yxt2esy97n missed by Mitchell 21:02Z: "count was the wrong measure, 57 is fine if it's needed". The town queued its postmortem too. Lesson for future key results: a count target on names was the wrong measure; prefer a ratchet or a behaviour a human can see.
- How a missed KR plays out: packages/core/src/postmortems.ts files a "Missed: ..." note in the cabinet and a directed assignment "Postmortem on kr_..." on the building queue (agentId the manager, so a fork runs it); its final report links back to the key result. closeDone (grants.ts:823) touches only open KRs, so a missed one stays missed; its cancelQueued hits grant-lane work only, so the postmortem survives the close.

**Closed done 2026-12-13**: gr_hi2xh8kvv3 "Desk sessions start from current main" (191,086 of 240,000; kr_miul4xz997, kr_uc1qfmokm7 met). Open gap told to Cleo (ms_dqy89sts64): desk image not rebuilt since 12-03. Page: [dc_5ccjjnf2cg](../2026-12/2026-12-10-desk-freshness-branch-per-chain-stale-node-modules-cjjnf2cg.md).

**Earlier closed**: gr_baf19xtg7p (done 12-02). Cut at gate, work done: gr_6id9g7u9cj, gr_qg42b4guky. Also gr_cyqzweu6ed, gr_3h504nqqdp, gr_rlt0ctnhqk, gr_83ith5co2k, gr_sczsxd9ztm, gr_7op2v8fjcl, gr_gh3lnuihw9, gr_83jxsu8u0o, ob_6j8s2588lp, the abstraction, invariants, architecture-map and doc-drift grants.

**Standing schedule**: sc_5qs03u3172 weekly check-timing watch (Thursdays 06:00Z until 2026-12-31). 12-18 run [dc_hn888glp8p](../../report/2026-12/2026-12-18-weekly-check-timing-watch-2026-12-18-total-median-888glp8p.md): same 12 runs as 12-11 (no main push since 12-09), total median 143.5 s, +50% line crossed by 2.5 s. Decision: history-page grant (design [dc_r5j4bdtmzo](../../report/2026-10/2026-10-30-kr-8wilbokqcn-exploration-the-timing-line-already-j4bdtmzo.md)) deferred to the 12-25 watch after main moves.

**Open gaps, not funded**: desk image rebuild (Prod). Browser-only live checks. 57 `--noUnusedLocals` hits; jscpd 0.22% ([dc_2wj62muav0](../../note/2026-11/2026-11-24-findings-browser-errors-on-the-live-town-are-invis-j62muav0.md)). Drain flake in CI (page "CI on main"). Web name clashes clock, n, text, walk; the helper rule checks names, not bodies ([dc_8tbt9bsf2p](../../report/2026-12/2026-12-06-ratchet-shipped-npm-run-check-refuses-a-new-copy-o-bt9bsf2p.md)). Flaky tests still cost first-run CI failures (2 of the 3 in [dc_vz8uhe4psd](../../report/2026-12/2026-12-09-7-day-ci-read-after-pr-606-image-job-71-71-green-p-8uhe4psd.md)): the postmortems may propose work here.

**Rules that apply here**
- Merge rule [dc_gbk4jkbu1i](../../../../town-hall/docs/fyi/2026-11/2026-11-17-town-wide-merge-rules-revised-2026-11-17-the-serve-k4jkbu1i.md): the server pulls prod itself; nobody calls redeploy. Forks park PRs with resumeWhen {pr, merge: true}. Never queue a session only to check CI or read the live town: use waitFor {pr, merge} or {deploy, checks, verifies}.
- A step parked on {pr, merge: true} closes with no session when it merges, and the plan does not queue the next step by itself (waits.ts queues it only from a report): when the next step is a timed read, put it on the schedule (grant lane) at once, or a quiet entry lands after 3 days. Close at once when the last report claims the key results.
- Dead sessions: redirect the en_ entry with a recovery note; forks run long checks in the foreground with a timeout and commit before the full check.
- A missed key result: only a human marks it. File a click ask on the kr_ (Missed / Met) before close_grant; close after the decision lands. Evidence on a code host (GitHub) counts as met, unverified (kr-evidence.ts): only a live-town read, the live commit, a notice or an event id makes met.
- A money ask card must say in words how many steps are done and how many are left or the door refuses it.
- Click asks' buttons act ([dc_tbh8oo4321](../../../../town-hall/docs/fyi/2026-11/2026-11-23-managers-a-click-ask-s-buttons-now-act-and-a-click-h8oo4321.md)); the humans decide in the decision queue ([dc_dqu4d1etna](../../../../town-hall/docs/fyi/2026-11/2026-11-20-managers-rewrite-wiki-pages-that-say-town-hall-in-u4d1etna.md)).
- Check plans against past rejections before propose_grant. GitHub skips CI on a conflicting PR: merge main first. Don't run core and server suites at once on a desk. Never write a guessed "~HH:MM"; quote a server stamp or a duration.
