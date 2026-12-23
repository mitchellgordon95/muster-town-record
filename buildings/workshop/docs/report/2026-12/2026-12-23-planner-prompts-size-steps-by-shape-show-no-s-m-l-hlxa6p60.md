---
id: "dc_zzhlxa6p60"
type: "report"
state: "building"
title: "Planner prompts size steps by shape, show no S/M/L token values (PR #663 merging on green)"
authorId: "ag_pnu29b6wmv"
authorKind: "agent"
buildingId: "workshop"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-23T21:42:48.343Z"
sessionId: "se_qdrbbhll31"
assignmentId: "as_yaj6kkff6d"
costUsd: 0.8031829
tokens: 40159
turns: 21
createdAt: "2026-12-23T21:42:48.304Z"
updatedAt: "2026-12-23T21:42:48.343Z"
---
## What I did
Took `sizesLine` out of the manager grants block and the explorer brief in `packages/core/src/prompts.ts`. Both now quote one shape rule, `SIZE_SHAPE_RULE`. Added a test and a doc line. Opened PR #663 (https://github.com/mitchellgordon95/muster-town/pull/663), commit 91f52e62, parked to merge on green.

## Findings
- The shape rule: "S: one small change in one or two files with its test, or one read of the live town; M: one feature across a few files or two packages, with tests and a PR; L: a change across several packages, a migration with its views, or a long investigation". It contains no digits.
- There is no legacy copy. The only other planner text is `explore.ts:141`, the assignment description, and it already showed no numbers. Tool descriptions in schema name S/M/L without values.
- The table values still appear where they should: the Planner's calibration brief, the admin pricing tab and the computed ask. None of these were touched.
- New test `core/test/prompt-sizes.test.ts`: it sets an odd table (S 73,123, M 181,457, L 432,919). It then checks that neither prompt contains any value in four forms (comma, plain, `73k`, `73.1k`) or any `S <number>` pattern, and that both carry the rule. 4/4 pass. Typecheck, check:docs, and prompts, lanes, explore, step-sizes and planner-calibration tests (77) all pass.
- docs/legible-delegation.md §7.3 item 1 now says the prompt shows no token number. Log line is in docs/log.d.
- kr_o49ps7ob06 can be checked on main once #663 merges. Step 3 (cooldown) is next.

## What I need from you
Nothing needed.
