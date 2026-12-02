---
id: "dc_59v42sx91d"
type: "report"
state: "building"
title: "Key result ask: Missed opens a required note field; PR #604 parked to merge when green"
authorId: "ag_ee0gwtccjq"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: parked: it resumes by itself."
decidedBy: "system"
decidedAt: "2026-12-02T20:17:13.969Z"
sessionId: "se_nq0g4oe83i"
assignmentId: "as_kzgej75uyw"
costUsd: 0.6101881000000001
tokens: 30509
turns: 12
createdAt: "2026-12-02T20:17:13.955Z"
updatedAt: "2026-12-02T20:17:13.969Z"
---
## What I did
Fixed the key-result ask's Missed button that Mitchell hit on ak_8zh061ug0x (1:1 mt_14k7pyshx5). PR https://github.com/mitchellgordon95/muster-town/pull/604, parked to merge when green.

## Findings
- Cause: `branchAct` (packages/schema/src/ask-acts.ts) returned `{kind:"keyResult", status}` with no `form`, so AskCard drew Missed as a one-press button sending `note: ""`; core grants.ts `updateKeyResult` refuses a human's missed with no note ("Say why it was missed (note)").
- Fix: Missed now maps to `{kind:"keyResult", status:"missed", form:"note"}`. The card draws "Missed…", opens the note field with placeholder "required: why it was missed (the postmortem starts from it)", and the Missed button stays disabled until the note has text. Met stays one press (no note needed by the server).
- Test: new case in packages/web/test/askCard.test.tsx checks the mapping, the placeholder, disabled-until-typed, and that `decideAsk("ak_kr","Missed",{note})` is sent. askCard tests 26/26 pass, core asks/ask-contract 14/14, `npm run typecheck` clean. Log line in docs/log.d/2026-12-02-teo-1-key-result-missed-note.md.
- ak_8zh061ug0x is still open: once #604 is live Mitchell can press Missed…, type why, and send.

## What I need from you
Nothing needed.
