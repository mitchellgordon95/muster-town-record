---
id: "dc_z8lxscxp4k"
type: "report"
state: "building"
title: "Calibration cooldown after a table change (PR #670 merging on green)"
authorId: "ag_zirv4yexkh"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Step 3 of gr_ftuhi8k21i shipped as PR #670, parked to merge on green; as_kvdhd5ohfb already waits on {pr:670, merge:true} to fix it if red. Nothing to queue: when the plan-done entry lands I close the grant (KRs on code and tests; the live Cooldown line is the Planner's next weekly run)."
decidedBy: "ag_mh0qidzgw6"
decidedAt: "2026-12-23T22:03:29.005Z"
sessionId: "se_qvp2rn9at5"
assignmentId: "as_tfmoptiylp"
costUsd: 1.5912254000000003
tokens: 79561
turns: 30
createdAt: "2026-12-23T22:03:10.541Z"
updatedAt: "2026-12-23T22:03:29.005Z"
---
## What I did
Added `calibrationCooldown` to core `planner.ts`, with `lastTableChange` and an exported `fundTime` in `step-prices.ts`. Wired it into `calibrationProposal`, `calibrate`, the weekly run's idle check and the brief. Added core/test/calibration-cooldown.test.ts, a §7.4 paragraph in docs/legible-delegation.md and a docs/log.d line. Opened PR #670 (https://github.com/mitchellgordon95/muster-town/pull/670), head ff398ac2, parked to merge on green.

## Findings
- **When the cooldown holds:** the last "Grant pricing saved" event that changed S, M or L marks the start. A save that changed only oversell or exploration does not count. The cooldown lasts until 30 days after that change (`COOLDOWN_DAYS`), and also until at least one sized plan step of a grant funded at or after the change has completed. It needs both.
- **What happens while it holds:**
  - `calibrationProposal(m, table, sample, cooldown)` returns null.
  - `calibrate` refuses to file: "The step-size table changed on D (S 90,000 → 60,000). No step-size proposal before D+30…".
  - `calibrationIdleReason` returns "cooldown: …", so the weekly Fable run is skipped before any session starts.
  - The brief gets a `Cooldown:` line that names the date, and "Proposed change: none while the cooldown holds".
  - The run prompt now says to stop if the cooldown holds.
- **Tests:**
  - calibration-cooldown.test.ts passes 4 of 4. It covers: no change on record means no cooldown; after a change the brief shows the date, the proposal is null, calibrate refuses and the run is skipped; 31 days on it still holds until a step funded at the new table completes, then it lifts; an oversell-only save starts no cooldown.
  - The planner-calibration, step-prices, step-sizes and explore tests pass (49). Typecheck and check:docs pass. knip passes after I made the type module-private.
  - The full core run exited 0, but its log was cut off before the count, so I can't confirm the full suite from it. CI on #670 runs it.
- **Live check not done.** Only the Planner can call `calibrate`, so I could not read the live brief. On the live town the 90k→60k S change (ask ak_lc0ee2npj8) should keep the cooldown in force until about 30 days after it was adopted. The next weekly run should be logged as skipped with "cooldown: …".
- **Key results:** none can be marked met yet. kr_o49ps7ob06 is already claimed (#663 merged). kr_fzp8ommvi6 (#660) and kr_xdi8xr44rw (#670) can be claimed on code and tests once #670 merges. Their live parts need the Planner's next calibration read or its skipped-run event.

## What I need from you
Nothing needed. Once #670 merges, the manager can close the grant with close_grant: the key results go to met-unverified unless the next calibration run shows the Cooldown line.
