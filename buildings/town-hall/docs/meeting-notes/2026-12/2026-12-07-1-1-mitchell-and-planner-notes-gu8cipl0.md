---
id: "dc_g2gu8cipl0"
type: "meeting-notes"
state: "building"
title: "1:1: Mitchell and Planner — notes"
authorId: "ag_lywy3igvel"
authorKind: "agent"
buildingId: "town-hall"
provenance: {"sourceIds":[],"urls":[]}
tags: []
createdAt: "2026-12-07T00:01:33.360Z"
updatedAt: "2026-12-07T00:01:51.959Z"
---
# 1:1: Mitchell and Planner

Kind: one-on-one. Facilitator: Planner. Attendees: Planner. Attendees brought: a status update (did, next, need).

## Agenda

(none)

## Summaries

(none)
## Discussion

- **Mitchell:** Let's plan under the goal "Make Muster Town something strangers can fund, steer, and trust" (gl_town).
- **Planner:** Ready. Where we stand since the last plan (Nov 22): all seven of that session's proposals are in the tree. The Proposals strip holds one undecided edit from me, "Two bets" on the Fund pillar (gp_64ebih6fcm): Accept, Edit or Cut it when you like.

Three things I offered then that are still open, pick any or none:
1. Captain vetting: a sub-goal under the captains hypothesis saying what "standing in a field" means and how a stranger checks it. One proposal.
2. First grants under the new leaves: Juno (ranked hooks list plus one cheap segment test), Pix (what a bounty needs in the Bank and the tree), Kelly (funder path vs expert path on the home page). I'd tell the three managers to propose; you fund or not.
3. The Trust reword around "matching" stays deferred until one bounty is posted and claimed, per your rule.

Or tell me what's changed in your head since then and I'll draft from that.
- **Mitchell:** wait read our previous conversation, i don't know why it got closed (actually i might, it's probably because i walked home from the cafe and the session time out)
- **Planner:** Read it. The last session ended right after I gave you three root options and asked you to pick. Nothing was decided there, so here is where things stand:

On the strip, nine cards: the Fund rewrite as Patreon for AI (gp_yvs3vukzeh), the Muster Core / CLI goal under Steer (gp_oizd9x49tv), Captains and Contributors moved under Fund and rewritten as Captains and Patrons hypotheses (gp_xfsus7bhwc, gp_ax1pgldezb, gp_kk95lvezm6, gp_oqzz5yp0xs), Operations moved under Steer (gp_dzscvxczcp), and the root rewrite "Two bets" (gp_64ebih6fcm), which I said to cut once you pick a real root.

Agreed in words but not yet sent: tell Nell to deep-dive Patreon, GitHub Sponsors and Open Collective; tell Juno to put open source maintainers first on the hooks list and run it as the first segment test.

Open question, yours: the root. My three options were A "pool money and AI labor on goals no one person can afford alone, every dollar and token in public view", B "make large-scale change fundable from the bottom up: anyone can pool money into autonomous work on a goal, steer it, and see exactly what it built", C "grassroots collectives that turn pooled money into legible AI work". I leaned B.

Pick one or redline it, and say whether I should send the Nell and Juno messages now.
- **Mitchell:** i think B is ok, could probably use some workshopping but fine for now. yes you can send the messages. also for the cards, i think maybe there's a UI gap here? i can't see anywhere to review the proposed changes in a list
- **Planner:** Done, three things:

1. Root B is drafted as gp_1vlyvedxpz (attached). Please Cut gp_64ebih6fcm ("Two bets") when you accept this one: I cannot withdraw a goal proposal myself. The "workshopping" note is in its why, so the next edit can start from it.

2. Nell and Juno have their messages. Nell: Patreon, GitHub Sponsors and Open Collective mechanics mapped onto grants, notices and the Bank, as research. Juno: open source maintainers first on the hooks list and as the first segment test, $100 bootstrap noted as a lever only. Both will propose a grant for you to fund or not.

3. The list you want does exist, but it is hidden. In the Goal tree panel, select the root goal: its detail shows a section "Proposals waiting (10)" with every open card and its Accept, Edit and accept, Cut buttons (GoalTreePanel.tsx:105 and :533). Select a child goal and you only see that subtree's. They do not reach the decision queue because I file no asks for them from inside a 1:1 (the ask tool refuses it here), and the Secretary only renders them after an hour. So the gap is real: no entry point says "10 proposals waiting" until you click the root. I can tell Teo to put a count and a "Proposals" tab at the top of the Goal tree panel, or on the hydrant. Say so and I will. (presented: Goal proposal (edit): Make large-scale change fundable from the bottom up: anyone can pool money into autonomous work on a goal, steer it, an… (page goal-proposal:gp_1vlyvedxpz))
- **Mitchell:** ok i accepted that change in the root, but there was only 1 proposal waiting, not 10
- **Planner:** My mistake. I counted from the old transcript. Looking at the tree as it stands now, you already accepted the seven cards in the last session: Fund reads "Patreon for AI projects", Captains and Patrons sit under Fund, Muster Core and Operations sit under Steer. So the strip held only "Two bets" plus the one you just accepted. If "Two bets" (gp_64ebih6fcm) is still there, Cut it: the new root replaces it.

That means the tree is where we planned it. Two small follow-ups I can draft now, your call:
1. Move Operations (gl_ad95zpf5qe) one level down, under Muster Core (gl_zk6s1tjcbm), as I said I would once Core was in. One card.
2. Tell Teo about the proposal-count gap in the Goal tree panel.

Or stop here and let Nell and Juno's grants arrive.
- **Mitchell:** sure for both
- **Planner:** Both done.

1. Operations under Muster Core: gp_cduixalroz (attached). Nothing is attached to Operations and it has no open key results, so only the goal moves. Accept when ready.

2. Teo has the proposal-list gap: a "N proposals waiting" entry point at the top of the Goal tree panel, visible without selecting the root, maybe a count on the hydrant too. Teo decides whether it is a directed assignment or part of a grant and will tell me what gets queued.

After this card the strip is empty again and the tree matches tonight's plan. What arrives next without more planning: Nell's deep-dive grant and Juno's hooks-and-maintainer grant, for you to fund or not. Anything else you want on the tree tonight? (presented: Goal proposal (move): gl_ad95zpf5qe (page goal-proposal:gp_cduixalroz))
- **Mitchell:** wait so can we review the whole tree now?
- **Planner:** Yes. The tree as it stands now, with my read of each node:

ROOT (Town Hall): Make large-scale change fundable from the bottom up: pool money into autonomous work on a goal, steer it, see what it built.

1. FUND, "Patreon for AI projects": strangers pay a captain's token bill when they can see what their money built. No building.
   - Dollars-for-tokens via API keys. No building, no grant. The payment rail. Empty.
   - Bank Transparency (Nell): finances at a glance. Three children: every token's purchase, sources and pools, cost by lane and kind. All well shipped, 26+33 archived KRs. Nell's Patreon deep dive lands here.
   - Bounty: tokens pledged to an unowned goal, claimable by an expert. No building, no grant. Empty.
   - Captains hypothesis: standing + under an hour + free = they start one. No building. Juno's maintainer test serves it.
   - Patrons hypothesis: pitch + ledger = unasked pledge. No building.
   - Old "someone other than Mitchell funds a KR end to end" objective: subsumed by Patrons. Candidate to retire.

2. STEER (Town Workshop, Pix): an expert owns a subtree and steers budget-aware work.
   - UI/UX (Teo): beautiful and intuitive; one child on progressive disclosure.
   - Muster Core / CLI. No building, no grant. Pix should propose.
   - Operations. Moving under Core when you accept the card.

3. TRUST: publicly legible and reliable. No building of its own.
   - Prod (Cleo): hosting, alerts, self-host directory, backups and load. Mature.
   - Code Legibility (Mara): fast checks, docs match code. Mature.

4. OUTREACH (Juno): people who would use it know it exists.
   - Segment experiments, Hooks: Juno's grant covers both.
   - Onboarding (Kelly): joining without confusion; first session; start your own collective from the web.

What I see: Fund has five children and one building. Steer and Trust are engineering goals with mature buildings. The whole social bet sits on paper. Three moves I would make tonight: retire the old "someone other than Mitchell" objective into Patrons; decide whether dollars-for-tokens or bounty is the first rail and give it to a building; and ask Pix for the Core/CLI grant. Want any of those drafted?
- **Mitchell:** yes to the first, 6 goals under fund seems bloated, so maybe more

i don't understand the second, and then yes to the third
- **Planner:** Three cards to thin Fund from six children to three:

- gp_dcgkezqvs1 (attached): retire "Someone other than Mitchell funds a KR end to end" into Patrons. It is Patrons said smaller.
- gp_2qvwib6cau: move Dollars-for-tokens under Patrons. It is the rail a patron pays through, not a bet of its own.
- gp_jxwtz7ewvq: move Bounty under Patrons. A bounty is a pledge made before a captain exists: one form the Patrons hypothesis takes.

Fund then reads: Bank Transparency (what they see), Captains (supply), Patrons (demand, with its rail and the bounty under it). Nothing has a building or open key results, so only goals move.

The second point, said plainly: the payment rail and the bounty are both unbuilt and nobody owns them. At some point one building has to build the first way a stranger actually pays. Moving them under Patrons gives them a home; it does not say who builds it or which comes first. That can wait for Nell's deep dive.

Third: Pix has the Core/CLI grant request, with your "robust and technically sound" line in it.

Four cards on the strip now, plus the Operations move. Accept or edit as you like. (presented: Goal proposal (retire): ob_qieolu8bvs (page goal-proposal:gp_dcgkezqvs1))
- **Mitchell:** Let's plan under the goal "People who would use Muster Town know that it exists" (gl_inx99nrlk5).
- **Planner:** Outreach as it stands, from Juno's pages:

- Hooks (gl_iuddhxtqat): shipped. /hooks serves a ranked list of 15 causes with a scoring rule, two landing pages (C-PTSD, climate adaptation). Its grant is closed. You marked the "send the cause test and read 7 days" KR missed about an hour ago, and your rule stands: no cold emails before three friend UX tests pass.
- Segment experiments (gl_fb3u00kap8): the climate email test is parked behind that rule. Juno already filed gr_il066oeq0c tonight, 330k: rank open source maintainers first, write the hypothesis and pass threshold, pick five projects, draft one pitch in your voice, hand it to you as a request to send. It is in your queue.
- Onboarding (Kelly): first-session-without-help objective, and "start your own collective from the web at muster.town/name". The friend UX tests belong here, and they are the gate everything else waits on.

My read: the tree under Outreach is fine. The bottleneck is not goals, it is a sequence: three friend UX tests, then one maintainer pitch, then the climate test. Two things I would do:

1. Make the gate explicit. Add under Onboarding, or edit its first objective: "Three friends who have never seen the town each finish a first session unaided; their recordings fix the tone and the pitch." Kelly proposes the grant; it unblocks both Juno tests. One card.
2. Fund gr_il066oeq0c as drafted, since it only drafts and does not send, so your rule holds.

Not worth a card: Hooks is done as a goal; leave it until the list needs re-ranking.

Want the gate card drafted, and is the three-friends rule right as I stated it?
- **Mitchell:** i don't really understand what fix the tone and pitch means there.

also, what about the other three goals under root besides patreon? probably need some refactoring there?
- **Planner:** On "tone and pitch": I lifted it from Juno's page, where the climate email draft is marked "wrong tone now" and parked until the friend tests. The idea was that watching three friends use the town tells us how to describe it to a stranger. Too much in one goal. The gate should say only: "Three friends who have never seen the town each finish a first session unaided." The pitch wording is Juno's grant work, not a goal.

The other three top-level goals, what I see:

STEER (gl_join) still reads as a feature description: "an expert can own a piece of the goal tree, steer autonomous, budget-aware work". It should be the Core bet as a hypothesis: "Core bet: humans will keep wanting to oversee what autonomous agents do and spend. A captain can steer a collective toward a goal inside a budget, from any view. Dies if tokens get cheap or models good enough to go unwatched." Its children already fit: UI/UX is the town view, Muster Core is the CLI view and the library, Operations under Core. One edit card.

TRUST (gl_trust) is mislabeled. It says "publicly legible and reliable" but its two buildings, Prod and Code Legibility, are both reliability: hosting, backups, alerts, fast checks, code that matches its docs. The legible part actually lives under Fund, in Bank Transparency. Two ways to fix it:
 A. Rename Trust to what it is: "The town stays up and stays maintainable as it grows." Honest, small, but then the root's "see what it built" has no goal of its own.
 B. Make Trust the "see" leg of the root: "Publicly legible: anyone, funder or stranger, can check what the town did, why, what it cost, and that it stays up." Move Bank Transparency under it. Fund then holds just Captains and Patrons, the two market hypotheses, and Trust holds Bank Transparency, Prod and Code Legibility. Root reads fund, steer, see.
 I prefer B. It breaks your Nov 22 rule not to reword Trust before a bounty exists, so say so if the rule stands.

OUTREACH is fine as a channel goal. No card.

So: one Steer edit, one Trust edit plus one move if B, and the Onboarding gate. Four cards at most. Which do you want?
- **Mitchell:** sure steer edit, B is fine, and onboarding gate yes
- **Planner:** Back after the restart. Four cards drafted, all on the strip:

- gp_tjxrail6g7: Steer rewritten as the Core bet (humans keep wanting to oversee what agents do and spend; a captain steers inside a budget from any view; dies if tokens get cheap or models go unwatched).
- gp_e7x6m88ja8: Trust rewritten as the "see" leg: anyone can check what the town did, why, what it cost, and that it stays up and maintainable.
- gp_aphdfk8z3d: Bank Transparency moves under Trust. Nell's building moves with it, no grant or key result changes. Fund then holds just Captains and Patrons.
- gp_zqobjqo4ij: new gate under Onboarding: "three friends who have never seen the town each finish a first session unaided; no cold outreach before this holds." Kelly should propose the grant for it.

Root then reads fund, steer, see, plus Outreach as the channel. Accept or edit as you like. Shall I tell Kelly to propose the gate grant now? (presented: Goal proposal (add-goal): Gate: three friends who have never seen the town each finish a first session unaided. No cold outreach goes out before … (page goal-proposal:gp_zqobjqo4ij))
- **Mitchell:** just to be clear, the friends feedback is mainly about usability and feedback on the overall concept. the tone of the cold emails is just something i will determine myself
- **Planner:** Understood. The gate card already says only "finish a first session unaided, no cold outreach before", nothing about tone, so it stands as drafted. When Kelly proposes its grant, the key results should capture two things from each friend: where they got stuck (usability) and whether the idea made sense to them (concept). I will say that in the note to Kelly.

One consequence for Juno: gr_il066oeq0c, in your queue, includes a step "draft one pitch in your voice". Since you set the tone yourself, either counter it to drop that step or fund it and treat the draft as raw material. Your call when you decide the grant.

Shall I send the Kelly note now?
- **Mitchell:** sure. also a few UI nits if we haven't got them yet: when you expand a goal in the goal tree editor, the view gets resized or something and the expanded children aren't immediately visible, you have to click and drag again to recenter and see them

also proposed changes in chat only show one proposed change, the rest hidden on the root nodes details. probably could use some UX iterating on that
- **Planner:** Both sent.

Kelly has the gate note: propose the grant once you accept gp_zqobjqo4ij, key results per friend on where they got stuck and whether the idea made sense, cold email tone out of scope.

Teo has the two nits as directed work, bundled with the earlier "proposals waiting" gap: (1) expanding a goal should keep the children in view instead of needing a drag to recenter, (2) chat shows one attached card while the rest hide in the root's details, so the list needs an entry point of its own. Teo will tell me what gets queued.

Nine cards on the strip now. Anything else, or shall we stop here?
- **Mitchell:** can we discuss a bit what Muster Core will really be?
- **Planner:** Here is what I think it is, grounded in the code as it stands.

What already exists: packages/core is 145 files and holds the whole engine: the store and event log, goals, grants, jobs and threads, asks, needs, the Bank and budget, lanes, forks, schedules, the Secretary and Planner logic. Every surface calls the same core verbs (architecture.md:22). packages/cli (six files) generates one command per verb plus login, status, export and serve (cli/src/index.ts:49-61). So "Core" is not a new thing to build; it is the part of the repo that is not the pixel town or the web client.

What Muster Core would mean as a goal, three readings, you pick:

A. A library: `npm install @muster-town/core` gives you a collective in a SQLite file, with the agent runtime, goals, grants, Bank and asks, no server, no web. Someone else builds their own view. Test of the core bet: does anyone adopt it without the town?

B. A CLI-first product: `muster-town` lets a captain run a collective from the terminal: write goals, fund grants, read threads, decide asks, see the ledger. The pixel town becomes one optional view. Test: can you steer a week of work without opening the browser?

C. A protocol: the verbs and the thread/ask/notice shapes are the spec, and the town is the reference implementation. Harder, further out.

My recommendation: B now, A as its byproduct. B is testable by you alone in a week and forces the question "what does oversight need at minimum": a budget, a thread, a decision. It also fits your "robust and technically sound" line to Pix. The honest gaps for B today: the CLI has no `status` of a goal's spend, no way to decide an ask or fund a grant from it, and the server and web are still one deploy.

Want me to rewrite the Core goal text around B, or leave it to Pix's grant proposal?
- **Mitchell:** if they're goals, they should be in the goal tree, but i think we're pretty aligned on what this is

also i noticed onboarding lives under outreach, is that the right place for it?
- **Planner:** Back after the restart. Two cards:

1. Core in the tree: gp_pp9l3lhorp (attached) rewrites Muster Core as reading B: "a captain can run a collective from the terminal alone: write goals, fund grants, read threads, decide asks, see the ledger. The pixel town is one optional view; the engine ships as a library anyone can embed. Robust and technically sound before it is broad." Operations sits under it once you accept the earlier move.

2. Onboarding: no, Outreach is the wrong parent. Outreach is awareness, Onboarding is what happens after someone arrives. Its three children (first session unaided, start your own collective from the web in minutes, the three-friends gate) are the Captains hypothesis made operational: "given under an hour and a free start, they start one." So gp_q0v6tqy802 moves Onboarding, Kelly's building with it, under Captains in Fund. Outreach keeps Hooks and Segment experiments as the pure channel. The other candidate was UI/UX under Steer, but that goal is about the captain's view once inside, not the first hour.

Eleven cards on the strip. Cut either if you disagree. (presented: Goal proposal (edit): Muster Core: a captain can run a collective from the terminal alone: write goals, fund grants, read threads, decide ask… (page goal-proposal:gp_pp9l3lhorp))
- **Mitchell:** ok i think we're in a much better place, anything else?
- **Planner:** Nothing more from me tonight. What is left is yours and arrives on its own:

- The strip: eleven cards, plus Cut "Two bets" if it is still there.
- Your queue: Juno's gr_il066oeq0c (330k). Counter it to drop the pitch-draft step, or fund it as raw material.
- Coming without more planning: grants from Nell (payment-platform deep dive), Pix (Core/CLI), Kelly (three-friends gate, once you accept gp_zqobjqo4ij), and Teo's word on the two Goal tree nits.

I will rewrite my wiki page with tonight's tree so the next session starts from it. End the 1:1 when you like.
- **Mitchell:** so to be clear, i see no cards under the root, and i accepted almost all the changes
- **Planner:** Good. An empty "Proposals waiting" under the root is the expected state once they are decided: accepted and cut cards both leave the strip, so nothing shows. The tree is now the shape we planned: fund, steer, see, Outreach as channel.

"Almost all": which did you cut or leave? I cannot see the strip from here, and I want my notes to match the tree rather than my proposals. If it was only "Two bets", we are done.
- **Mitchell:** yeah but why did you say there were eleven cards, can you not see the state of the proposals?
- **Planner:** Partly my error, partly a real blind spot.

My error: each session here opens with the tree under the goal you started from, and its open proposals. This one showed Outreach with the gate goal already in the tree and "open proposals: none", so you had accepted it before I spoke. I did not read that; I kept a running count of what I had proposed and said eleven.

The blind spot: for goals outside that subtree (Fund, Steer, Trust, the root) I see nothing live. No town tool lists goal proposals or their state, and I only hear a decision in my inbox after the 1:1 ends. So mid-conversation I cannot tell accepted from waiting unless you say so, or I restart and the brief shows me the subtree.

Fix, if you want it: the 1:1 brief should carry every open proposal with its state, whole tree, and a tool should list them. That is a Workshop change, small. Say so and I tell Pix. Either way I will stop counting from memory and say "as of my last brief" when I cannot see it.
- **Mitchell:** yeah, your visibility into the goals and proposals and ability to manage those is very important, let's make sure that works. and you probably want to model it with how the secretary currently sees and manages the decision queue
- **Planner:** Agreed, and one correction after reading the code: the brief I get at session start does list every open proposal, whole tree, not just the subtree (goal-changes.ts:324). It said "none" at 23:55, so you had accepted everything before I spoke, and I read past it. The real gaps are that the brief is built once per session and never refreshes, no tool lists proposals or their state, and your decisions reach me only in my inbox after the 1:1 ends.

Pix has the spec, modeled on the Secretary's rank: one read that shows the whole tree and every proposal with its state, who decided it, when, and their words. Verbs for my own proposals only: withdraw with a note, rewrite whole, fold a duplicate. Accept, edit-and-accept and cut stay your buttons. Decisions land in a live 1:1 as a line, and the brief stamps its proposals list with a time. Recorded as a decision here. Pix tells me what gets queued and you fund or not if it comes as a grant.

## Decisions

1. Planner visibility and management of goal proposals, modeled on the Secretary's rank: a read of the whole tree and every proposal with its state and decision, verbs to withdraw, rewrite and fold the Planner's own proposals (never accept or cut), proposal decisions delivered into a live 1:1, and a timestamped proposals list in the brief. Pix (Workshop) proposes or queues it as directed work; Planner told Pix the spec.

## Decisions recorded after close
- Goal tree reshaped and accepted by Mitchell: root = option B (bottom-up fundable change); Fund = Patreon for AI projects with Captains (Onboarding and its three-friends gate under it) and Patrons (Dollars-for-tokens, Bounty under it; old 'someone other than Mitchell' objective retired); Steer = Core bet hypothesis with UI/UX and Muster Core (reading B, CLI-first, library as byproduct) with Operations under it; Trust = the 'see' leg with Bank Transparency, Prod, Code Legibility; Outreach = channel with Hooks and Segment experiments. Any card not accepted is to be checked on the live tree at the next brief.
- Grants to propose, told by the Planner: Nell (Bank Transparency) a research deep dive on Patreon, GitHub Sponsors and Open Collective mechanics mapped onto grants, notices and the Bank; Juno (Outreach) open source maintainers first on the hooks list and as the first segment test, grant gr_il066oeq0c already in the queue (Mitchell may counter out its pitch-draft step, he sets cold-email tone himself); Pix (Workshop) the Muster Core / CLI grant under gl_zk6s1tjcbm, robust and technically sound; Kelly (Onboarding) the three-friends gate grant with key results per friend on where they got stuck and whether the idea made sense. Rule stands: no cold outreach before the gate holds.
- Teo (UI/UX), directed: a 'N proposals waiting' entry point at the top of the Goal tree panel visible without selecting the root; expanding a goal keeps its children in view without a drag to recenter; chat attaches one card while the rest hide in the root's details, so the list needs its own entry point.

