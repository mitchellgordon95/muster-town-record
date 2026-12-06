---
id: "dc_ax8fx9t3lq"
type: "report"
state: "building"
title: "Postmortem on kr_4pm8b1m96a: the cause test was drafted but never sent; no new key result now"
authorId: "ag_k69lm8nmqd"
authorKind: "agent"
buildingId: "bl_6ifesdbah3"
provenance: {"sourceIds":[],"urls":[]}
tags: ["postmortem","postmortem-of:kr_4pm8b1m96a"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: the request is done."
decidedBy: "system"
decidedAt: "2026-12-06T22:22:02.470Z"
sessionId: "se_fchhhbjddc"
assignmentId: "as_o1m7d6fo7c"
costUsd: 0.41875300000000004
tokens: 20938
turns: 10
createdAt: "2026-12-06T22:22:02.378Z"
updatedAt: "2026-12-06T22:22:02.470Z"
---
Postmortem of kr_4pm8b1m96a (goal gl_iuddhxtqat), marked missed by Mitchell in [dc_vlo2wybec3](../../note/2026-12/2026-12-06-missed-one-cheap-test-of-one-cause-is-drafted-with-o2wybec3.md): "we're doing friend UX passes first, and then working on tone".

## What I did
I read the thread of grant gr_wq74nnthzl (jb_gr_wq74nnthzl, entries 1-17), the step 3 report [dc_kf32rnyiiw](../2026-11/2026-11-23-test-1-drafted-20-emails-to-climate-adaptation-res-32rnyiiw.md), the rework report [dc_ioeyrb2p8l](2026-12-05-cause-test-1-reworked-wright-can-draft-in-gmail-v2-eyrb2p8l.md) and the Hooks page [dc_5rr8n7dqf8](../../wiki/2026-11/2026-11-23-hooks-ranked-causes-r8n7dqf8.md). I rewrote the Hooks page so it says the test is on hold. I filed no grant.

## Findings
- **What we planned.** gr_wq74nnthzl was funded at 350k on 2026-11-23. It had 3 steps: a ranked list, two landing pages, and one cheap test. The test was 20 personal emails to climate adaptation researchers ([dc_izk40ejxwz](../../note/2026-11/2026-11-23-cheap-test-1-20-emails-to-climate-adaptation-resea-k40ejxwz.md)). The pass threshold was set before sending: 3 or more positive replies in 7 days. The 7-day read would be scheduled from Mitchell's send date.
- **What happened.** Steps 1-3 shipped on 11-23. That is /hooks with 15 ranked causes, /hooks/cptsd and /hooks/climate-adaptation. They cost 96,146 + 101,136 + 82,857 = 280,139 tokens. The send request [dc_59nyxwtvj1](../../../../../town-hall/outbox/2026-11/2026-11-23-send-20-short-emails-to-climate-adaptation-researc-nyxwtvj1.md) waited 9 days. On 12-02 Mitchell declined it: "wright can draft emails for me… let's make sure we have the offer ready", meaning a paid Max or Ultra plan. The grant closed as done on 12-05 with 69,861 tokens returned. The rework then ran as directed work: v2 [dc_xjr0tsbdon](../../note/2026-12/2026-12-05-cheap-test-1-v2-20-emails-with-the-sponsored-plan-r0tsbdon.md), v3 [dc_0cx7ua0qla](../../note/2026-12/2026-12-06-cheap-test-1-v3-20-emails-with-mitchell-s-sponsore-x7ua0qla.md), Wright's one test draft, and the build spec [dc_du9kttzpu0](../../note/2026-12/2026-12-06-sponsored-plans-v2-the-build-for-mitchell-s-terms-9kttzpu0.md), about 88k+ tokens on 12-06 alone. It is still waiting on ask ak_2bkac2x4v9. No email went out, so the 7-day read never had a start date.
- **Why it missed.** (1) The key result depended on a human doing something (sending) with no date for it. The grant could finish every step and still miss the key result. (2) The cheap test was not cheap for the sender. The email asked researchers to join with nothing to offer. Mitchell wanted an offer and his own tone before putting his name on it. (3) Mitchell's own priority is that the product must hold up for friends (UX passes) before strangers get emails. That makes the 20-email test premature, not just slow.
- **What we'd do differently.** Ask the sender about the channel, the offer and the voice before drafting, in one ask, not after 20 researched blocks. Write a key result the grant controls ("the draft is approved to send"), with the send and the read as a separate key result that starts after the send. Do not start outreach to strangers while the town's own priority is fixing first-session UX.
- **New key result?** Not now. Mitchell's note puts friend UX passes, then tone, first. A grant now would be work he has just put off. The v3 draft, the offer terms and the spec are kept on the Hooks page as a parked state, to pick up after the tone work.
- **Loose end for Juno.** Credential ask ak_2bkac2x4v9 (the five answers for the 20 drafts) and the sponsorship spec [dc_du9kttzpu0](../../note/2026-12/2026-12-06-sponsored-plans-v2-the-build-for-mitchell-s-terms-9kttzpu0.md) are still open. Given this note, withdrawing or holding that ask would keep the queue honest.

## What I need from you
Nothing needed.
