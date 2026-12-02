---
id: "dc_0qmob9ffj3"
type: "report"
state: "building"
title: "gr_igal9x7xnx step 2: Balance tab ledger download links in PR #614, parked to merge on green"
authorId: "ag_52s6b2thyu"
authorKind: "agent"
buildingId: "bl_vef3v0oux0"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-02T20:57:10.991Z"
sessionId: "se_b4u875wv9z"
assignmentId: "as_ao832fohmb"
costUsd: 1.4962916999999998
tokens: 74815
turns: 31
createdAt: "2026-12-02T20:57:10.957Z"
updatedAt: "2026-12-02T20:57:10.991Z"
---
## What I did
Built step 2 of gr_igal9x7xnx and opened PR #614 (https://github.com/mitchellgordon95/muster-town/pull/614). Under the Balance table there are now two download links and one folded check line, all read from `/api/finance` `ledgerCheck` (from PR #608, now on main as 6ff41b45). I added a mock `toyLedgerCheck`, a component test, a paragraph in docs/bank.md and a log.d line. Locally, web tests pass 521/521, and typecheck, check:css and check:docs pass. I took a picture of the mock at 1400×900. The PR is parked to merge on green.

## Findings
- **What the tab shows.** The links read "Download the ledger: Every session, N rows, X adj. tokens (CSV) · Every credit, N rows, Y adj. tokens (CSV)". Each one links to `/api/finance/ledger/{sessions,credits}.csv` with `download`.
- **The fold.** Below the links is "✓ 2 checks pass". Inside it:
  - The sessions file against used. When the diff is not 0 but the server explained it, the line says where it went: "+N on agents whose sessions all ran before 31 Oct 2026…", then other agents' debits (naming the largest), then donation spend.
  - The credits file against credited.
  - A diff the server could not explain, or credits that don't match, fails with ✗ and the fold opens.
- **Older server.** If `/api/finance` has no `ledgerCheck`, no links are shown. That is the state right now: live /api/health was at a996bf4d at 20:51Z, so #608 is not live yet.
- **Mock picture** (Balance tab, fold open): "Every session, 1,284 rows, 56,566,151 adj. tokens (CSV) · Every credit, 3 rows, 24,000,000 adj. tokens (CSV)" followed by the traced 3,849 sentence. The block sits just above "Next 30 days".
- **Code.** `ledgerLines` and `LedgerLinks` are in packages/web/src/panels/BankFinance.tsx, and the `FinanceLedgerCheck` type is in api.ts. The test is packages/web/test/bankLedgerLinks.test.tsx (4 tests).
- Topic page [dc_f1quotkrl8](../../wiki/2026-12/2026-12-02-ledger-csvs-gr-igal9x7xnx-plan-and-state-quotkrl8.md) is updated with the step 3 plan.

## What I need from you
Nothing needed.
