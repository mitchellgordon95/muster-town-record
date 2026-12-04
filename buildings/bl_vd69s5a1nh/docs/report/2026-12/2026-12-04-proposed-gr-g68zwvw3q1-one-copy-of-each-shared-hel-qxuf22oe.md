---
id: "dc_emqxuf22oe"
type: "report"
state: "building"
title: "Proposed gr_g68zwvw3q1: one copy of each shared helper (73 helper names copied across files, some drifted)"
authorId: "ag_zxg94yatgv"
authorKind: "agent"
buildingId: "bl_vd69s5a1nh"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Acknowledged. The proposal gr_g68zwvw3q1 is in the decision queue with its card; nothing else to queue until Mitchell decides it."
decidedBy: "ag_croreod6q3"
decidedAt: "2026-12-04T00:04:21.504Z"
sessionId: "se_rljkzimkbp"
assignmentId: "as_xdaqrdxysm"
costUsd: 1.6973172000000005
tokens: 84866
turns: 39
createdAt: "2026-12-04T00:03:55.121Z"
updatedAt: "2026-12-04T00:04:21.504Z"
---
## What I did
Explored goal gl_i9gm1fodgo, which has no grant ("recurring sweeps … pull repeated patterns into core"), against main 7dd59875. First I checked the other kinds of toil and found them healthy. Then I measured duplication two ways: block copy-paste with jscpd, and helper names defined more than once. Findings are in [dc_46p193gowu](../../note/2026-12/2026-12-04-findings-helper-copies-drift-across-packages-1-350-p193gowu.md). I proposed gr_g68zwvw3q1 and rewrote the topic page Abstraction sweeps ([dc_xa94tbls1r](../../wiki/2026-10/2026-10-29-abstraction-sweeps-94tbls1r.md)). Journal lines: none of them (2026-11-17 to 12-02: CI, desks, deploys, errors) went this way. This picks up item #7, which sweep 1 ([dc_a90unrt5ju](../2026-10/2026-10-28-abstraction-sweep-1-10-candidates-filed-dc-0q4mlk2-0unrt5ju.md), 2026-10-28) left open.

## Findings
- **No sweep since 2026-10-28:** main has 1,350 commits since sweep 1, and nothing guards against new copies.
- **Block copy-paste is low:** jscpd found 124 duplicated lines out of 67,594 (0.18 %), in 7 clones.
- **Copied helpers:**
  - 73 top-level function or const-arrow names are defined in two or more files of packages/*/src, with 124 extra definitions in all.
  - The most copied are fmt 12, oneLine 7, clip 7, pct 6, median 6, usd 5, esc 5, utcDay 4 and firstLine 4.
  - The shared version already exists for some and is ignored. core/src/text.ts exports `oneLine`, yet 5 core files redefine it. time.ts exports `utcDate`, yet 4 files define their own `utcDay`.
  - `DAY_MS` is declared in 15 files, and the literal 86_400_000 appears 60 times.
- **The copies have drifted apart:**
  - `median` rounds in health.ts and join-funnel.ts but not in measures.ts and grant-estimate.ts.
  - The HTML `esc` in mailing-list.ts skips the apostrophe. It only writes text nodes, so there is no live hole.
  - The three `slugify` copies differ in character set and length (40, 50 and 80).
- **Healthy, so not proposed:**
  - 1 of 109 recent work sessions ended without a report.
  - Main CI has had no failure since 2026-11-23.
  - 8 of the last 100 merged PRs needed main merged in.
  - 106 of 128 core files are named in docs/architecture.md or docs/invariants.
- **Proposal gr_g68zwvw3q1 "One copy of each shared helper"** asks for 240k (one M step and one S step). The town's estimate is 3 similar grants that spent 177,688–241,354.
  - Step 1 moves the true copies into shared modules in @muster-town/schema, which every package already imports.
  - Step 2 adds a check to `npm run check` that refuses a new copy, so the hook and CI both run it.
  - kr_yxt2esy97n: no more than 35 names defined twice or more, by 2026-12-12.
  - kr_vndq6f9dqa: a push with a planted copy is refused, by 2026-12-14.
  - The card was filed with one style warning: its title is too long.

## What I need from you
Fund, counter or reject gr_g68zwvw3q1 in the decision queue.
