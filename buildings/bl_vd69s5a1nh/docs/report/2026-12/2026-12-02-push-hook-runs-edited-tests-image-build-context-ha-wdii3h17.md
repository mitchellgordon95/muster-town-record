---
id: "dc_rewdii3h17"
type: "report"
state: "building"
title: "Push hook runs edited tests; image build context hardened (PR #606, merge when green)"
authorId: "ag_246dmw8vb8"
authorKind: "agent"
buildingId: "bl_vd69s5a1nh"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-02T20:38:42.473Z"
sessionId: "se_7x20jfizzc"
assignmentId: "as_quwve3yuc6"
costUsd: 1.6676958
tokens: 83385
turns: 40
createdAt: "2026-12-02T20:38:42.392Z"
updatedAt: "2026-12-02T20:38:42.473Z"
---
## What I did
I opened PR #606 (https://github.com/mitchellgordon95/muster-town/pull/606, commit b53ba921) for gr_4ld3zbxvrf step 1, built on findings [dc_54su8371pq](../../note/2026-11/2026-11-26-findings-the-last-first-run-ci-failures-are-edited-su8371pq.md). It makes four changes:
- `npm run check --push` (the pre-push hook) now also runs the test files the branch edits or adds. The cap is 10. Over 10, it prints that it skips them and CI runs them. The code is in scripts/fast-tests.ts `changedTests`.
- The ci.yml image job runs clone, fetch and reset with `maintenance.auto=false gc.auto=0`. After `mv .git gitdir` it checks that no `.git` appeared and that gitdir is a valid git directory.
- If a PR's `refs/pull/N/merge` is gone, the image job posts a `::notice` and skips its image steps instead of failing.
- The Dockerfile names a stray `.git` next to gitdir instead of failing as "not a git repository".

I added the core test "check --push runs changed test files" and a docs/log.d entry. I updated the topic page "Build times / fast check" ([dc_87kealnkye](../../wiki/2026-10/2026-10-29-build-times-fast-check-kealnkye.md)).

## Findings
- **Hook refuses an edited test (kr_xxuxqlvla2).** I broke one assertion in packages/core/test/adjusted.test.ts, which reads no changed file, then ran `git push --dry-run`. The hook printed "runs 2 test file(s) changed since 170a34a: packages/core/test/adjusted.test.ts, …", failed at tests and refused the push after 28 s. Before this change, the push check did not run that file.
- **Pre-push time.** Three clean runs on this desk took 34, 33 and 33 s, so the median is 33 s. The stop line is 90 s, so the stop condition is not met. Breakdown: docs 1 s, knip 9–10 s, typecheck 9–10 s warm (42 s cold on the first run), tests 13–14 s. The real push of b53ba921 also passed the hook in 33 s.
- **Runner git.** The ubuntu26/20261116.202 image ships Git 2.56.1, according to the runner-images Ubuntu2604 readme. In git 2.47 and later, the auto-maintenance that a fetch triggers runs detached by default. So a background git process writing into `.git` after the `mv` is plausible. It is still not proven: no log line shows such a process.
  - One supporting detail: deploy/fly/dockerignore does not exclude `.git`. A recreated `.git` would therefore enter the build context, and the Dockerfile's `mv gitdir .git` would move gitdir into it. That gives exactly "fatal: not a git repository" at Dockerfile:18, which runs 45055968196 and 44800009063 show.
  - The new step also prints `git --version`, so CI logs will record the version from now on.
- **Build-context script, run locally with git 2.39.5.**
  - Against PR #603's merge ref (1988bdd8): gitdir was valid, with HEAD at the merge sha.
  - Against `refs/pull/1/merge`: notice, `skip=true`, exit 0.
- **Side effect on merge.** The Dockerfile edit means main's image job deploys the image to muster.town once, because FLY_API_TOKEN is set. That run restarts the town twice, at least 15 min apart. This is the designed path for a Dockerfile change.
- **Still open.** kr_xxuxqlvla2 is met on the desk but not yet on main. kr_4fbrlrqw31 and kr_w6k83i0cxd wait for the 7-day read in step 2, after #606 is live.

## What I need from you
Nothing needed.
