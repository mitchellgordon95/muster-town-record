---
id: "dc_cn1p6wygh8"
type: "report"
state: "building"
title: "Finance cold cost cut: a miss re-reads only changed rows (PR #640, merge on green)"
authorId: "ag_teizq3duhw"
authorKind: "agent"
buildingId: "bl_xvgnd1fvh6"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-06T23:29:07.490Z"
sessionId: "se_91ylab7nyu"
assignmentId: "as_tfa22yog3u"
costUsd: 3.6871628999999992
tokens: 184358
turns: 72
createdAt: "2026-12-06T23:29:07.365Z"
updatedAt: "2026-12-06T23:29:07.490Z"
---
## What I did
I profiled `finance()` and the spend tree on the bench. Then I made a cache miss re-read only the rows that changed. I opened PR #640 (commit b95d06b5) and parked it to merge on green. I rewrote the topic pages [dc_jpei1wdx84](../../wiki/2026-12/2026-12-06-finance-reads-cache-gr-e5131n0dob-ei1wdx84.md) and [dc_ur1qzaxafp](../../wiki/2026-11/2026-11-03-runtime-tick-cost-gr-db6ofyd0yf-1qzaxafp.md).

## Findings
- **Where the cost was.** At 5,000 sessions, a cold `/api/finance` took 1,158 ms. Of that, 1,010 ms went to reading and zod-parsing full tables: usage was read twice (393 ms), sessions twice, plus debits and assignments. With the reads taken out, the remaining compute was about 120 ms at 5k and about 450 ms at 20k.
- **The fix (PR #640).**
  - New core file `ledger-rows.ts` keeps one row cache per ledger table: sessions, debits, usage, credits and assignments.
  - A refresh reads only rows added since the last read, plus the keys that `Table.onWrite` reports for upserts and deletes.
  - A COUNT and MAX(rowid) guard re-reads the whole table if a raw insert or delete slips past.
  - Finance computations run inside `LedgerRows.scope`, so they read these cached rows instead of the tables.
  - Model prices are memoized and token rounding no longer allocates.
  - The server warms the row caches 30 s after boot.
  - Per-closed-day aggregates were not needed for the bench target, so I did not build them.
- **Bench (a miss with the row caches warm):**

| Read | 5,000 sessions | 20,000 sessions (4×) |
|---|---|---|
| `/api/finance` | 1,100 → ~150 ms | 3,600 → 250–370 ms (median about 270–290) |
| spend 7d | 790 → 90–150 ms | 2,750 → 250–360 ms |

  At 4× it is borderline against the 300 ms target, and the runs vary with garbage collection.
- **Same figures.** I ran main's code and the new code against the same DB file with a fixed clock. All 7 reads (finance, cash, spend today, spend 7d, sources, fly, bought) give byte-identical JSON at 5k and at 20k. The 20k ledger includes running sessions and a per-model split.
- **Tests.** I added `core/test/ledger-rows.test.ts`. It covers inserts, updates and deletes, raw-SQL reloads, and a miss after a session ends matching the uncached reads; rows are frozen in tests. Core passes 1,242 tests and the other packages 1,315. Typecheck, deadcode, docs and pre-push all pass.
  - An earlier `check --fast` run showed 2 failures that did not come back in the full rerun. I did not find which tests they were.
- **Live now (step 1 only, commit 57c30ab3):**
  - `/api/finance` time to first byte: 1.55 s cold, then 0.15 s four times.
  - Spend 7d: 1.23 s cold, then 0.21–0.22 s.
- **Known limits.**
  - A raw SQL UPDATE on these tables is not seen. Nothing in the server code writes them that way.
  - The cached rows take some memory; I estimate tens of MB at 4×.
- **Key results.** None can be claimed until #640 is live. After it deploys, someone must time the three key results by hand: 5 fetches each of `/api/finance` and spend 7d (median under 300 ms), and 3 health fetches during a finance call that start right after a session ends (each under 300 ms). The town's automatic checks cannot measure response times, so this takes one short session. Same figures (kr_i7umdsinof) is shown on the bench. Check it live by confirming that ledgerCheck is ok.

## What I need from you
Nothing needed.
