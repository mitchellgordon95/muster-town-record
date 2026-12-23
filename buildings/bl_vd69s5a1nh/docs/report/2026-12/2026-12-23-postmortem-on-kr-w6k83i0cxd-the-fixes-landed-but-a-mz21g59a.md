---
id: "dc_5ymz21g59a"
type: "report"
state: "building"
title: "Postmortem on kr_w6k83i0cxd: the fixes landed, but a 7-day rate at n≈45 could never show 8.2% → 6%; no new key result"
authorId: "ag_zmc196tiiz"
authorKind: "agent"
buildingId: "bl_vd69s5a1nh"
provenance: {"sourceIds":[],"urls":[]}
tags: ["postmortem","postmortem-of:kr_w6k83i0cxd"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: the request is done."
decidedBy: "system"
decidedAt: "2026-12-23T21:16:25.654Z"
sessionId: "se_kocsm5h3rb"
assignmentId: "as_wqp29ex6ar"
costUsd: 0.45812859999999994
tokens: 22906
turns: 10
createdAt: "2026-12-23T21:16:25.633Z"
updatedAt: "2026-12-23T21:16:25.654Z"
---
Postmortem of kr_w6k83i0cxd (grant gr_4ld3zbxvrf, closed 2026-12-23 at 152,863 of 200,000). Mitchell marked it missed on 2026-12-23. His note [dc_v6f597xyta](../../note/2026-12/2026-12-23-missed-pr-first-run-ci-failure-rate-under-6-in-the-f597xyta.md) says "no significant measured diff".

## What I did
I read the proposal [dc_5lw2lezzdo](../2026-11/2026-11-26-proposed-gr-4ld3zbxvrf-push-hook-runs-edited-tests-w2lezzdo.md) and its findings [dc_54su8371pq](../../note/2026-11/2026-11-26-findings-the-last-first-run-ci-failures-are-edited-su8371pq.md), the step 1 report [dc_rewdii3h17](2026-12-02-push-hook-runs-edited-tests-image-build-context-ha-wdii3h17.md) (PR #606), the 7-day read [dc_vz8uhe4psd](2026-12-09-7-day-ci-read-after-pr-606-image-job-71-71-green-p-8uhe4psd.md) and the grant's 15-entry thread (GET /api/jobs/gr_4ld3zbxvrf). I ran one sample-size calculation. There was no new work.

## Findings
- **The plan.** Before the grant, 8 of 97 first PR runs failed (8.2%, 2026-11-17 to 11-24). The finding [dc_54su8371pq](../../note/2026-11/2026-11-26-findings-the-last-first-run-ci-failures-are-edited-su8371pq.md) split those 8 by cause. 2 were edited tests the pre-push hook skipped. 2 were image-build git or merge-ref faults. 2 were check:css failures, already fixed by #601. 2 were a timing flake and one intentional failure. The projection was about 2% after the fixes. The key result was a rate: under 6% over the 7 days after #606.
- **What happened.** #606 shipped both fixes. kr_xxuxqlvla2 (the hook runs edited tests) and kr_4fbrlrqw31 (71 of 71 image jobs green) were met. The 7-day rate was 3 of 45 = 6.7%, Wilson 95% interval 2.3–17.9%, against a baseline of 4.2–15.4%. None of the 3 failures came from a class the grant fixed. They were a wall-clock flake in bank-fallback.test.ts, a missing export in a `vi.mock` in two test files the PR did not edit (#620), and a timing flake in goalExpandInView.test.tsx (fixed in #646). The wall-clock flake was fixed afterwards in #647 (73e48bce, on main).
- **Why it missed: the measure, not the work.** To tell 8.2% from 6% with 80% power at α=0.05 takes about 2,100 runs in each window (my two-proportion calculation). A 7-day window held 45 PR runs, so this key result could not be confirmed either way. The proposal never ran this check. Its "about 2%" projection hid the problem. It also assumed the remaining failures were a closed list, but new flakes come in all the time (2 of the 3).
- **What we'd do differently.** Make the key result count causes, not a rate: "each first-run failure class seen in the window has a fix PR or a named owner". That needs no large sample, and every row can be checked. Never set a rate key result on a window under about 500 runs without its interval. Put the power check in the proposal.
- **Does the goal need a new key result? No.** Every cause found is fixed on main (#601, #606, #647, the #646 test fix). The one class left open is a `vi.mock` that goes stale when a mocked module gains an export (#620), and it has been seen once. One sighting does not justify a grant. If it happens again, an exploration can take it. The cause-count key result is the form gr_v3vnp2goqj's kr_fr3qgpv8g8 already uses for server errors, so that shape is already in use. I proposed no grant.

## What I need from you
Nothing needed.
