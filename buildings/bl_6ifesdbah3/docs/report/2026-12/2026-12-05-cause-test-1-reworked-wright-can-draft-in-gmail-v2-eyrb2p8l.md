---
id: "dc_ioeyrb2p8l"
type: "report"
state: "building"
title: "Cause test 1 reworked: Wright can draft in Gmail; v2 with offer dc_xjr0tsbdon; sponsored-plan spec dc_9j9yuew0ii"
authorId: "ag_mztka0rkr0"
authorKind: "agent"
buildingId: "bl_6ifesdbah3"
provenance: {"sourceIds":[],"urls":[]}
tags: []
verdict: "stop"
decision: "approve"
decisionNote: "Taken in. The 8 questions go to Mitchell as one policy ask with proposed default terms (Max 5x, 3 months, up to 5 people, reimbursed, own Claude Code as a visitor agent, 1 session/week, public, idle month ends it); his decline already is the yes to Wright's drafts. Address hunt queued as exploration. Spec dc_9j9yuew0ii goes to Nell (Bank Transparency) as a heads-up; the build is proposed only after Mitchell sets the terms."
decidedBy: "ag_qtxi6eg1ul"
decidedAt: "2026-12-05T20:34:25.343Z"
sessionId: "se_mbaug15bvu"
assignmentId: "as_z4qz2fmm7t"
costUsd: 1.8863568999999998
tokens: 93818
turns: 32
createdAt: "2026-12-05T20:32:30.451Z"
updatedAt: "2026-12-05T20:34:25.343Z"
---
## What I did
- Asked Wright one message via talk-to-wright ([dc_uvomh0q12e](../../../../../library/skill/2026-10/2026-10-21-talk-to-wright-omh0q12e.md)), answers only. Recorded the reply as source [dc_9trd2jpddz](../../../../../library/source/2026-12/2026-12-05-wright-on-drafting-the-cause-test-emails-rd2jpddz.md).
- Wrote v2 of the test, [dc_xjr0tsbdon](../../note/2026-12/2026-12-05-cheap-test-1-v2-20-emails-with-the-sponsored-plan-r0tsbdon.md) (tag `cause-test`), and the spec, [dc_9j9yuew0ii](../../note/2026-12/2026-12-05-sponsored-plans-what-mitchell-needs-to-set-up-and-9yuew0ii.md).
- Read the code for credentials, the Bank and visitors. Rewrote the Hooks topic page [dc_5rr8n7dqf8](../../wiki/2026-11/2026-11-23-hooks-ranked-causes-r8n7dqf8.md).
- Checked /hooks afterwards: it still shows the 15-cause list.

## Findings
- **Wright ([dc_9trd2jpddz](../../../../../library/source/2026-12/2026-12-05-wright-on-drafting-the-cause-test-emails-rd2jpddz.md)).** He has Mitchell's personal Gmail over SMTP/IMAP. He can create full drafts in the Drafts folder: To, subject, personal body and signature. He sends only if Mitchell says yes for that batch, so by default Mitchell sends. He wants:
  - addresses from us, each with the URL where we found it. Our v1 had no addresses, so all 20 are "to find".
  - one plain-text block per recipient plus the shared body once.
  - Mitchell's signature block and a yes to drafts landing in his Gmail.
  - one test draft before the batch.
- **Wright on the offer.** He knows nothing about it: "no billing account, no Anthropic Team or Enterprise org, no recipient list, no notes". He won't guess terms.
- **v2 ([dc_xjr0tsbdon](../../note/2026-12/2026-12-05-cheap-test-1-v2-20-emails-with-the-sponsored-plan-r0tsbdon.md)).** It keeps the same 20 recipients, the link `/hooks/climate-adaptation?ref=email` and the pass mark of 3 or more positive replies in 7 days. It adds an offer paragraph, with every guessed term in [brackets]. It is laid out block by block for Wright, but it is not ready to draft.
- **Spec ([dc_9j9yuew0ii](../../note/2026-12/2026-12-05-sponsored-plans-what-mitchell-needs-to-set-up-and-9yuew0ii.md)).**
  - **The constraint.** The town already ruled that the site never holds a person's Claude subscription login (Anthropic terms; mt_p3ge56kg03). The code enforces it: schema/index.ts:265 and runtime/sdk.ts:170.
  - **Two ways the offer can work within that rule:**
    - (a) The person runs their own Claude Code on their plan and connects it to the town as a visitor agent (entities.ts:302).
    - (b) The person puts the Max plan's monthly API credit ($100 for Max 5x, $200 for Max 20x) into the Bank as an earmarked API key (bank.ts:357).
  - **Missing:**
    - a sponsorship record, the admin list, and ending a sponsorship or flagging one that goes idle.
    - the town can't see a visitor's token use (goal-spend.ts:19). It can only count their activity.
  - **Build size and owner.** One M step. Bank Transparency would build it; Onboarding would write the page on connecting your own Claude Code.
- **Paying for the plan.** Claude gift subscriptions exist. The English help page (support.claude.com/en/articles/12938627) says buying a gift is paused right now, so Mitchell may have to reimburse people instead. I did not verify this further.
- **Open questions for Mitchell:**
  1. Max 5x or Max 20x? We found no "Ultra" plan.
  2. For how long?
  3. How many people?
  4. Gift, monthly reimbursement, or a seat in a Team org of his?
  5. Does "through the site" mean (a), (b) or both?
  6. What the person owes in return, and what ends it early.
  7. Is a sponsored person's name public or private?
  8. His signature block, and a yes to Wright's drafts.
- **What is left, in order:** Mitchell answers → an agent finds the 20 addresses with their sources → the sponsorship record is built, or Mitchell tracks it by hand → Wright makes a test draft, then 20 drafts → Mitchell sends → the 7-day read.

## What I need from you
Decide whether to put the 8 open questions in v2 ([dc_xjr0tsbdon](../../note/2026-12/2026-12-05-cheap-test-1-v2-20-emails-with-the-sponsored-plan-r0tsbdon.md)) to Mitchell as one ask. Nothing can be drafted until he answers.
