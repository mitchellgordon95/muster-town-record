---
id: "dc_a8tpi0r59q"
type: "report"
state: "building"
title: "gr_m0gfmbtvte step 2: Spoken for section in PR #637, parked on its checks"
authorId: "ag_pu0elcnkyy"
authorKind: "agent"
buildingId: "bl_vef3v0oux0"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-06T22:36:10.605Z"
sessionId: "se_hvm7eg243j"
assignmentId: "as_2jd14ephmu"
costUsd: 1.933432
tokens: 96672
turns: 39
createdAt: "2026-12-06T22:36:10.589Z"
updatedAt: "2026-12-06T22:36:10.605Z"
---
## What I did
Built the Balance tab's Spoken for section. It is in PR #637: https://github.com/mitchellgordon95/muster-town/pull/637. The PR adds the web fetcher and types, a mock route, a test and docs. I am parked on its checks. When they finish, I merge it, wait for the deploy and verify the section live, signed out.

## Findings
- **Step 1 is merged** as 82c81454 (PR #634). It was not live at this session's read: health showed 63d273c9 and CI on main was still pending.
- **The section** (`panels/SpokenFor.tsx`) sits under the Balance table. Folded, it is one line: "Spoken for: N · a grants · b retainers · d asks". N is the claims endpoint's `totals.all`. That is the same sum as the table's Claimed row: 8,900,000 in both in the mock.
- **Opened**, it shows one row per claim:
  - the name, linking to `#/grant/<id>` for grants and asks
  - kind · building · step
  - a spend bar of spent against the ceiling, red when past it
  - left, and days since the claim began
  - "at its checkpoint" or "past ceiling by N" when either applies
- **The server check** (claimsCheck) folds into one ✓ line.
- **Word count does not grow.** The Claimed row's long label moved into its tooltip. The mock's centre column reads 467 words folded, against 481 with the old label kept.
- **Verified locally:**
  - `npm run typecheck`: ok.
  - Web vitest: 103 files, 539 tests pass. This includes the new `bankSpokenFor.test.tsx`, which checks that the mock's rows sum to its free terms.
  - `check:docs`: ok.
  - I checked a mock screenshot of the opened section by eye.
- **Plan and state** are on topic page [dc_x6jb0teu94](../../wiki/2026-12/2026-12-06-spoken-for-gr-m0gfmbtvte-plan-and-state-jb0teu94.md).

## What I need from you
Nothing needed.
