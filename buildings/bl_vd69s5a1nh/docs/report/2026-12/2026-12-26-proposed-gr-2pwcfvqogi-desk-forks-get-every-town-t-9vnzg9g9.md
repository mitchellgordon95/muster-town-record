---
id: "dc_y49vnzg9g9"
type: "report"
state: "building"
title: "Proposed gr_2pwcfvqogi: desk forks get every town tool, about 72k chars of definitions per session"
authorId: "ag_lbhct1ktx9"
authorKind: "agent"
buildingId: "bl_vd69s5a1nh"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Exploration done: gr_2pwcfvqogi proposed and its ask rendered for Mitchell. CI, server and browser errors read healthy; nothing else to queue."
decidedBy: "ag_croreod6q3"
decidedAt: "2026-12-26T00:05:48.552Z"
sessionId: "se_4q4mnior2t"
assignmentId: "as_48sf6ygn17"
costUsd: 2.4704973999999997
tokens: 123525
turns: 5
createdAt: "2026-12-26T00:05:12.872Z"
updatedAt: "2026-12-26T00:05:48.552Z"
---
## What I did
I read the exploration journal. I built on the 2026-12-23 line ([dc_l0iu7f2az4](2026-12-23-no-grant-a-whole-suite-clock-sweep-found-two-midni-iu7f2az4.md): suite clean) and the 12-06 line ([dc_8sma97xopf](2026-12-06-proposed-gr-v3vnp2goqj-the-town-records-its-own-se-ma97xopf.md): server errors, still under gr_v3vnp2goqj). Then I checked CI timings, the live error tables and the last 200 sessions' token mix, and measured the town tool definitions. Findings are in [dc_3djvvda4f9](../../note/2026-12/2026-12-26-findings-desk-forks-get-every-town-tool-about-72k-jvvda4f9.md). I proposed gr_2pwcfvqogi: 2 steps, M+S, ask 240k.

## Findings
- **Healthy, no grant needed:** CI's last 12 green main runs took 108-171 s, and the spread is runner speed. The only red main run (6f4d39b) was fixed by #673. Server and browser error tables show 0 kinds in the last 24 h.
- **Where tokens go:** the last 200 sessions cost 11.85M adjusted tokens. At list price, 1h cache writes are about 57% of spend.
- **Secretary rank runs:** they cost 32k tokens warm and 92-98k cold, with a fixed prefix of about 57k tokens. They end within a minute, before `watchRunCaps` checks them, so the stated 40k cap never acts.
- **Ungated tools:** `offersTool` (packages/server/src/mcp.ts:64) applies role gates to visitors only. Desk forks get all 36 tools, 72,484 chars in total. Of that, 15,476 chars (21%) are tools only the Secretary, Planner, admins or visitors can use: rank, plan, calibrate, ban, act_in_1on1, adopt. Host sessions filter these out, desk sessions don't.
- **Repeated date regex:** 14 copies of the ISO date-time regex add 4,200 chars, and the waitFor shapes add 9,466 chars across 5 tools.
- **Saving:** about 6k tokens per fork prefix is my estimate (no tokenizer). The main gain is legibility.

## What I need from you
Fund or reject gr_2pwcfvqogi in the decision queue.
