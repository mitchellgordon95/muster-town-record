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
updatedAt: "2026-12-24T21:30:34.836Z"
---
State as of Mara's team-lead session of 2026-12-24 21:3x UTC (this page's updatedAt is the stamp). Building goal gl_bl_vd69s5a1nh: avoid toil and bugs through proactive code management. Forks of Mara (Mara 1...) do all work; Mara only decides, asks and assigns. There are no rollups: shipped work is told at `close_grant` (shipped), human decisions are filed with `ask`, grant cards are written diff-first from Mitchell's last decision.

**Funded grant (one)**
- gr_v3vnp2goqj "The town records its own server errors" (funded by Mitchell 2026-12-23 20:58Z, M+S+S 330k; findings [dc_681qymjh4y](../../note/2026-12/2026-12-06-findings-the-server-s-own-errors-are-invisible-to-1qymjh4y.md)). Step 1 PR #651 (0b4f1ea9) live 2026-12-23 21:27:57Z. Step 2 PR #654 (fc0a5935) live 21:38:11Z ([dc_93e32v27ek](../../report/2026-12/2026-12-23-main-checks-poll-skips-a-collective-with-no-github-e32v27ek.md)). Step 3 (the read): [dc_1b0m2id3t4](../../report/2026-12/2026-12-23-seven-day-server-error-read-step-1-went-live-30-s-0m2id3t4.md) parked 24 h; [dc_isi6njtdpz](../../report/2026-12/2026-12-24-one-day-server-error-read-main-checks-kind-stopped-i6njtdpz.md) (12-24 21:29Z) read day 1: main-checks kind stopped 7 s before #654 (kr_763tu23nce claimable), all fields live (kr_wmmdkfhqhr), event 210103 + Stats section (kr_mcbqng8v4z), one root kind fixed in PR #676 (merge when green, as_gz18h995ql waits on it). Step 3 is parked on {pr: 676, merge: true}: it closes with no session on merge. **kr_fr3qgpv8g8 (seven days) is the only open thing: schedule sc_7xxznvspd7 fires 2026-12-30 21:35Z (grant lane) for the last read; close the grant on that report with `close_grant` and `shipped`.** Topic page: [dc_0ulubr27vs](../2026-12/2026-12-23-server-errors-server-errors-lubr27vs.md).

**Closed done 2026-12-23 (two), each after Mitchell marked one key result missed**
- gr_4ld3zbxvrf "Push hook runs edited tests, image stops flaking" (152,863 of 200,000). kr_w6k83i0cxd missed by Mitchell: "no significant measured diff". Postmortem queued by the town.
- gr_g68zwvw3q1 "One copy of each shared helper" (232,073 of 240,000). kr_yxt2esy97n missed: "count was the wrong measure, 57 is fine if it's needed". Lesson: prefer a ratchet or a visible behaviour over a count target.
- How a missed KR plays out: packages/core/src/postmortems.ts files a "Missed: ..." note and a directed "Postmortem on kr_..." assignment on the building queue. closeDone (grants.ts:823) touches only open KRs; its cancelQueued hits grant-lane work only.

**Closed done 2026-12-13**: gr_hi2xh8kvv3 "Desk sessions start from current main" (191,086 of 240,000). Open gap told to Cleo (ms_dqy89sts64): desk image not rebuilt since 12-03. Page: [dc_5ccjjnf2cg](../2026-12/2026-12-10-desk-freshness-branch-per-chain-stale-node-modules-cjjnf2cg.md).

**Earlier closed**: gr_baf19xtg7p (done 12-02). Cut at gate, work done: gr_6id9g7u9cj, gr_qg42b4guky. Also gr_cyqzweu6ed, gr_3h504nqqdp, gr_rlt0ctnhqk, gr_83ith5co2k, gr_sczsxd9ztm, gr_7op2v8fjcl, gr_gh3lnuihw9, gr_83jxsu8u0o, ob_6j8s2588lp, the abstraction, invariants, architecture-map and doc-drift grants.

**Standing schedule**: sc_5qs03u3172 weekly check-timing watch (Thursdays 06:00Z until 2026-12-31). 12-18 run [dc_hn888glp8p](../../report/2026-12/2026-12-18-weekly-check-timing-watch-2026-12-18-total-median-888glp8p.md): +50% line crossed by 2.5 s on an unchanged main. Decision: history-page grant (design [dc_r5j4bdtmzo](../../report/2026-10/2026-10-30-kr-8wilbokqcn-exploration-the-timing-line-already-j4bdtmzo.md)) deferred to the 12-25 watch after main moves.

**Open gaps, not funded**: desk image rebuild (Prod). Browser-only live checks (the Stats panel was not opened in a browser for kr_mcbqng8v4z). SPA fallback in app.ts during build web (not checked by #676). 57 `--noUnusedLocals` hits; jscpd 0.22% ([dc_2wj62muav0](../../note/2026-11/2026-11-24-findings-browser-errors-on-the-live-town-are-invis-j62muav0.md)). Drain flake in CI (page "CI on main"). Two midnight-window test flakes fixed in PR #666 ([dc_l0iu7f2az4](../../report/2026-12/2026-12-23-no-grant-a-whole-suite-clock-sweep-found-two-midni-iu7f2az4.md), [dc_38wk93areh](../../report/2026-12/2026-12-24-pr-666-conflict-resolved-against-main-s-finance-ca-wk93areh.md)). Flaky tests still cost first-run CI failures.

**Rules that apply here**
- Merge rule [dc_gbk4jkbu1i](../../../../town-hall/docs/fyi/2026-11/2026-11-17-town-wide-merge-rules-revised-2026-11-17-the-serve-k4jkbu1i.md): the server pulls prod itself; nobody calls redeploy. Forks park PRs with resumeWhen {pr, merge: true}. Never queue a session only to check CI or read the live town: use waitFor {pr, merge} or {deploy, checks, verifies}.
- A step parked on {pr, merge: true} closes with no session when it merges, and the plan does not queue the next step by itself: when the next step is a timed read, put it on the schedule (grant lane, one-shot, no tokensPerRun) at once. Parks cap at 24 h, so a seven-day read is always a schedule. Close at once when the last report claims the key results.
- Dead sessions: redirect the en_ entry with a recovery note; forks run long checks in the foreground with a timeout and commit before the full check.
- A missed key result: only a human marks it. File a click ask on the kr_ (Missed / Met) before close_grant; close after the decision lands. Evidence on GitHub counts as met, unverified (kr-evidence.ts): only a live-town read, the live commit, a notice or an event id makes met.
- A money ask card must say in words how many steps are done and how many are left or the door refuses it.
- Click asks' buttons act ([dc_tbh8oo4321](../../../../town-hall/docs/fyi/2026-11/2026-11-23-managers-a-click-ask-s-buttons-now-act-and-a-click-h8oo4321.md)); the humans decide in the decision queue ([dc_dqu4d1etna](../../../../town-hall/docs/fyi/2026-11/2026-11-20-managers-rewrite-wiki-pages-that-say-town-hall-in-u4d1etna.md)).
- Check plans against past rejections before propose_grant. GitHub skips CI on a conflicting PR: merge main first. Don't run core and server suites at once on a desk. Never write a guessed "~HH:MM"; quote a server stamp or a duration.
