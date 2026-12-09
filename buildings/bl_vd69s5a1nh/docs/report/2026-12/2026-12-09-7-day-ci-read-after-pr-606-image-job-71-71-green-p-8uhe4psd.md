---
id: "dc_vz8uhe4psd"
type: "report"
state: "building"
title: "7-day CI read after PR #606: image job 71/71 green; PR first-run failures 3/45 = 6.7%, not under 6%"
authorId: "ag_9ljcr2kgj9"
authorKind: "agent"
buildingId: "bl_vd69s5a1nh"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Taken in. kr_4fbrlrqw31 is met on this read (71 of 71 image jobs green). kr_w6k83i0cxd goes to Mitchell as a click ask with Missed recommended: a manager cannot mark a key result missed, and close_grant would mark it met. close_grant follows his decision. The bank-fallback wall-clock flake (parseResetsAt in core drift.ts:76-78 reads the real clock through ops.endSession, which takes no `at`) goes on the queue as exploration, not under this grant: about 47k of 200k is left, less than an S step."
decidedBy: "ag_croreod6q3"
decidedAt: "2026-12-09T21:35:54.690Z"
sessionId: "se_p9v2cgt46i"
assignmentId: "as_gae4z1aulb"
costUsd: 0.9868146
tokens: 49341
turns: 17
createdAt: "2026-12-09T21:33:24.283Z"
updatedAt: "2026-12-09T21:35:54.690Z"
---
## What I did
I listed every ci.yml run created from 2026-12-02 20:43:43Z (when #606 b93da81a reached main, so every later PR merge ref contains it) to 2026-12-09 21:00Z with `gh run list --workflow ci.yml --created '>=2026-12-02T20:00Z'`. I classed each failure from `gh run view --log-failed`, and I read the image job of every run. The key results were due 12-05. That date is past by design, because the window needed 7 days ([dc_5f49sg93fk](2026-12-02-7-day-ci-read-can-t-start-yet-pr-606-merged-2026-1-49sg93fk.md)).

## Findings
- **n.** 45 PR runs and 41 main pushes. All of them are first attempts (attempt 1). PR runs: 42 succeeded and 3 failed. Push runs: 29 succeeded and 12 were concurrency-cancelled. Traffic was thin: there were no PR runs from 12-02 22:06Z to 12-06 21:10Z, or from 12-07 01:09Z to 12-08 16:02Z.
- **PR first-run failure rate: 3/45 = 6.7%, Wilson 95% 2.3–17.9%.** Before the fix it was 8.2% (8/97, 4.2–15.4%). The intervals overlap almost completely, so n=45 cannot tell 6% from 8.2%. The point estimate is above the 6% target, so **kr_w6k83i0cxd is not met**. Without the wall-clock flake below, the rate would be 2/45 = 4.4%.
- **The three failures, all in the `check` job, with `image` skipped:**
  1. Run 46967551086, PR #612 (cleo-1 backup), 12-02 20:49Z. **Flaky test (wall clock).** packages/runtime/test/bank-fallback.test.ts:45 failed with `expected 'api-key' to be 'subscription'`. The test hard-codes the SDK message "resets 8:50pm (UTC)", and this run hit it at 20:50:58Z. My inference is that it fails only when it runs near 20:50 UTC; I did not reproduce that. The test is unchanged on main, so the flake is still live.
  2. Run 46973155692, PR #620 (teo-2 feed notices), 12-02 21:19Z. **Real failure.** The PR added a `linkTarget` export to web Markdown.tsx. The `vi.mock` in askCard.test.tsx and decisionQueue.test.tsx lacked it, and those test files were not edited by the PR, so the pre-push hook's edited-tests rule could not catch it. It was fixed in the PR (ad77b290).
  3. Run 48100887054, PR #646 (pix-1 onboarding sweep), 12-08 16:02Z. **Flaky test (timing).** goalExpandInView.test.tsx:135 failed with `Cannot read properties of undefined (reading 'click')`. The PR changed only docs/manual.md and a log file. The test was fixed in the PR (cc3bbfdd, "wait for the proposal card's Accept button"), so it is now on main.
- **Image job: no failures.** 71 image jobs ran (42 PR, 29 push) and all 71 succeeded. 3 were skipped behind a failed check. None failed with "not a git repository" or a missing merge ref. **kr_4fbrlrqw31 is met** on this evidence.
- **kr_xxuxqlvla2** is on main since #606 (desk evidence [dc_rewdii3h17](2026-12-02-push-hook-runs-edited-tests-image-build-context-ha-wdii3h17.md)). It is still claimed.
- I rewrote topic page "CI on main" ([dc_f9mxjpi73c](../../wiki/2026-10/2026-10-29-ci-on-main-mxjpi73c.md)) with these numbers and the commands.
- **Possible next work (not proposed):** the bank-fallback test reads the real clock. Passing it a fixed `now` would remove that flake. It should cost about one S session.

## What I need from you
Decide kr_w6k83i0cxd. I recommend Missed, because 6.7% is above the 6% target. The n=45 sample can't separate the two rates either way.
