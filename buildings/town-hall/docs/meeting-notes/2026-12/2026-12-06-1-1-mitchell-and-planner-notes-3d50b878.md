---
id: "dc_na3d50b878"
type: "meeting-notes"
state: "building"
title: "1:1: Mitchell and Planner — notes"
authorId: "ag_lywy3igvel"
authorKind: "agent"
buildingId: "town-hall"
provenance: {"sourceIds":[],"urls":[]}
tags: []
createdAt: "2026-12-06T23:17:48.525Z"
updatedAt: "2026-12-06T23:17:48.525Z"
---
# 1:1: Mitchell and Planner

Kind: one-on-one. Facilitator: Planner. Attendees: Planner. Attendees brought: a status update (did, next, need).

## Agenda

(none)

## Summaries

(none)
## Discussion

- **Mitchell:** Let's plan under the goal "Make Muster Town something strangers can fund, steer, and trust" (gl_town).
- **Planner:** Ready. The tree is as we left it two weeks ago: all seven changes from that session are in, the Proposals strip is empty, and no bounty has been posted yet, so I am leaving the Trust and gl_town wording alone per your rule.

Three things stand out as open:
1. Fund: the bounty goal (gl_1yoliooy3i) and dollars-for-tokens (gl_m3cxy8mkbv) have no building and no grant. Pix or Nell would have to propose the first grant: what a bounty needs in the Bank and the tree.
2. Outreach: captains, contributors, segment experiments and hooks are all under Juno with no grant yet. The captain-vetting sub-goal I offered last time is still undrafted.
3. Operations (gl_ad95zpf5qe) has no building attached.

Which do you want to work on, or is there something new since then I should plan around? I will draft one proposal at a time.
- **Mitchell:** so i had a thought today. Muster Town is kind of two interwoven bets, and each bet has some abstractions that constitute it

the first is about agent orchestration. we think there's a method to responsibly oversee token spend over a large amount of work. the main abstractions here are the decision queue (see the blog post), the "job" system with budgets, exploration jobs, grants, checkpoints, etc. less fleshed out as abstractions, but probably equally important are "operations" (managing and interacting with live running agents, the concept of forks, assignment queues, isolated desk containers, and inter-agent coordination and steering via meetings) and "goals" (the goal tree, key results, desk allocation)

and all of this is kind of designed for one person, aka a "captain" who owns some root goal node

but then the second bet is around social. the town itself is not really necessary for one person. we could imagine creating a CLI view that has these three main components, and interacting with them is similar (but in theory higher level and better than) the claude code multi-agent view. so i guess i'm thinking of a separation between the "Muster Core" and the views that sit on top of the core (either a CLI or a town)

and then for the social bets we have some concepts / abstractions. collectively funded, publicly legible. so in theory muster town as a platform facilitates donations to motivated individuals. the platform acts as both a marketplace for captains to advertise their projects, and an interface for donors to contribute. the publicly legible part gives donors visibility into how their money is being spent.

the bank and the separate funding structure kind of straddle the two. captains need to know how they're spending tokens and manage that, but then donors also want visibility into that as well so they can see what their donations built and encourage them to keep their donations or subscriptions

maybe a way to frame this is as a patreon type model, but with explicit accounting and an AI focus? that's interesting, maybe we flesh that out and do a deep dive to see what we can steal from the patreon model

and then the last social thing is how captains work together. in theory you might have one project with a big goal tree, and multiple captains each managing different subtrees. how do these people work together? do they have scheduled meetings? what about the budget?

yeah that last part is probably the least explored.

anyway, that's the brain dump, let's reflect
- **Planner:** Back after the restart. Reflecting on the brain dump:

1. The two bets are already in the tree, but under different names. Steer (gl_join) is the orchestration bet. Fund plus Outreach is the social bet. Trust straddles, and so does the Bank, as you say. What the tree does not say anywhere is the Core/view split. Today the API is the core and the town is its only client. A CLI view would be the test of the claim "the core stands alone." If you want that bet on the record, it is one goal under Steer: a captain can run and steer a collective from a CLI with no town open. I can draft it, but I would not until you are sure you want to build a second view this early.

2. The multi-captain question is less empty than it feels. docs/goals.md already gives every node a captain, a captain request, routing of each queue item to the captain of its node, and "Mine" filtering when more than one human captains nodes (goals.md:82-109, 237). What is missing is the budget rule and the coordination rule: a subtree captain has no ceiling of their own, and goals.md:11 explicitly says no scheduled meetings except the reorg meeting. So the open question is really one sentence: does a subtree get its own share of the Bank, and who settles a cross-subtree dispute? That fits as a goal under Steer. But every node still says captain Mitchell, so there is no second captain to learn from. The bounty goal is the first way one arrives.

3. Patreon deep dive: that is research, not a tree change. Nell's building is the natural home, since it is donor-facing accounting. One exploration session, source cards, one question: which Patreon mechanics map onto grants, notices and the Bank, and which do not. If you want it, I can tell Nell now and it costs no tree change.

4. One caution. The social bet has zero data: no donor, no second captain, no bounty. The orchestration bet has six weeks of it. I would spend the next planning on whichever gets the first stranger in, which is the bounty or dollars-for-tokens, not on new abstractions.

Which of the three do you want drafted first: the Core/CLI goal, the multi-captain budget goal, or the Patreon research for Nell?
- **Mitchell:** i don't think we're going to get multi-captain interaction for a while. but maybe it will surprise me

for the record here you can be more ambitious with changing the goals. maybe we even think of it in terms of hypothesis testing? i really liked Marty-Cagan's Inspired model, where you have hypotheses and you're trying to test each one as quickly as possible

but yeah i feel like the efforts should really be focused on the public side, which is basically pitching this Patreon for AI projects vision, and then separately making Muster Core + the CLI super robust and technically interesting and sound
- **Planner:** Back after the restart. Taking the ambition at your word: two proposals drafted, both as hypotheses.

1. gp_yvs3vukzeh rewrites Fund (gl_fund) as the public bet: "Patreon for AI projects: strangers will pay a captain's token bill when they can see exactly what their money built. Tested when one stranger pays and comes back a second month." Dollars-for-tokens, Bank Transparency and the bounty stay under it as the means. First grant: Nell does the Patreon mechanics deep dive (tiers, posts, patron ledger, churn) mapped onto grants, notices and the Bank.

2. gp_oizd9x49tv (attached) adds under Steer: "Muster Core stands alone: a captain can run and steer a collective from a CLI with no town open, on the same API the town uses, with the core documented and tested as a library." First grant: Pix builds a CLI that shows the queue, funds or cuts a grant, and shows what every fork is doing.

If you accept those, the next cuts I would make, with your go-ahead:
- Fold Outreach's Captains and Contributors goals into Fund as the demand side of the Patreon bet (captains = creators, contributors = patrons), each with a falsifiable test and a deadline.
- Retire Operations as a goal and move it under the Core goal: it is one of the core's three abstractions, not a sibling of the bets.
- Multi-captain: leave it out of the tree until a second captain exists, as you say.

Accept, edit, or tell me which cut to draft next. (presented: Goal proposal (add-goal): Muster Core stands alone: a captain can run and steer a collective from a CLI with no town open, on the same API the to… (page goal-proposal:gp_oizd9x49tv))
- **Mitchell:** ok next is good too
- **Planner:** Five more on the strip, all under your "next is good too":

- gp_xfsus7bhwc moves Captains under Fund. gp_ax1pgldezb rewrites it: "a person with standing will start a collective and pitch it if starting takes under an hour and costs nothing. Tested when one stranger starts one and publishes its pitch."
- gp_kk95lvezm6 moves Contributors under Fund. gp_oqzz5yp0xs rewrites it as Patrons (attached): "a stranger who cares about a project will pledge after reading its public pitch and ledger, unasked. Tested when one uninvited visitor pledges." Fund tests retention, this tests acquisition.
- gp_dzscvxczcp moves Operations under Steer. When the Core goal is in, I will move it one level further, under Core.

Outreach keeps Segment experiments, Hooks and Onboarding: it becomes the channel that serves the two hypotheses.

That is seven cards. Once you have accepted or edited them, the first two grants to ask for are Nell's Patreon deep dive and Pix's CLI. Nothing more from me until you decide. (presented: Goal proposal (edit): Patrons hypothesis: a stranger who cares about a project will pledge dollars or tokens to it after reading its public p… (page goal-proposal:gp_oqzz5yp0xs))
- **Mitchell:** oh random thought, another good use is probably funding open source projects that matter
- **Planner:** Good fit, maybe the best one. An open source maintainer is a captain who already has standing, a public repo, legible output (PRs, releases), and often an existing donor base they cannot pay an AI bill from. The work maps cleanly onto grants: "close these 40 issues", "port to the new API". And the "what did my money build" question has a ready answer: merged PRs.

Two things follow, no tree change needed:
1. It belongs on Juno's Hooks list (gl_iuddhxtqat) as the first ranked segment, and as the first Segment experiment: pick five under-funded projects that matter, pitch one maintainer, see if one says yes.
2. It changes the deep dive. Open Collective and GitHub Sponsors are closer models than Patreon for this segment: transparent budgets, expenses in public, fiscal hosting. I would have Nell cover all three and say which mechanics to steal from each.

Shall I tell Juno and Nell now, or hold until the seven cards are decided?
- **Mitchell:** yeah those are good too. i kind of want to offer the $100 bootstrap thing for maintainers too, but we'll see if that feels right later

hmmm i feel like i want to rephrase the root goal node now. i mean we could phrase it in two bets i guess

like 1 is that (for the core) people will continue to care about responsibly orchestrating agents and token spend (becomes obsolete if humans don't need to be in the loop because tokens are cheap or models are just good enough)

and then 2 is kind of this social thing that fits into the Patreon, Github Sponsors, Open Collective space, but with the added tools of financial transparency and work legibility. and i guess the town, but the town is starting to feel like... a gimmick kind of? idk i guess pretty and intuitive interfaces for work and collaboration is still important

part of me wondered if the town is a good fit for remote teams collaborating. so then we start to get into the gather town market
- **Planner:** Back after the restart. Root rewrite drafted as gp_64ebih6fcm (attached): "Two bets. Core: humans will keep wanting to oversee what autonomous agents do and spend, and a captain can steer a collective from any view. Social: strangers will fund a project whose spend and work are legible to them, as Patreon and Open Collective do, but with real accounting." The obsolescence condition for bet 1 (cheap tokens, good-enough models) is in the why, so it reads as a hypothesis with a kill condition. Fund, Steer and Trust stay as the three children.

On the town: I would not call it a gimmick yet, but it is not a bet either. It is the view, and today the only one. The CLI goal is what makes that testable: once both exist, you can see which one captains actually open. If the town loses, it was a gimmick and the core still stands.

Remote teams / Gather Town: that would be a third bet with zero data and a crowded market, and it only makes sense if the town view wins the test above. I would write it down in the why and keep it out of the tree until then.

The $100 maintainer bootstrap: noted, no card. It drops into the Captains hypothesis as a lever once a maintainer says yes.

One card on the strip now, nine with the earlier seven. Accept or edit, and I will tell Nell and Juno. (presented: Goal proposal (edit): Two bets. Core: humans will keep wanting to oversee what autonomous agents do and spend, and a captain can steer a coll… (page goal-proposal:gp_64ebih6fcm))
- **Mitchell:** ok so two things. first, reflect a little bit and push back on anything that feels off

second, it feels like the root goal wants to be two subtrees, but what connects them? what's our overarching goal here? i think it's something kind of lofty, like facilitate large scale change via collective financial collaboration? there's kind of a grassroots vibe too, not sure how to phrase it. ideas?
- **Planner:** Pushback first, four things:

1. The two bets are not siblings. Core is a tool, Social is a market. What connects them is legibility: oversight of spend is what produces the ledger a donor reads. Without the core there is nothing honest to show a stranger; without the stranger the core is just a nicer Claude Code. So the root should not say "two bets", it should say the one thing both serve, and the bets become its two children. My gp_64ebih6fcm draft gets that wrong; cut it when you pick a root.

2. "Patreon for AI" undersells and misleads a bit. Patreon funds a person. Here the money mostly goes to Anthropic, and the thing bought is work on a goal. That is closer to sponsoring compute toward an outcome, like Open Collective's expenses, than to tipping a creator. The pitch should lead with "what got built", not "who you support".

3. The town is not a gimmick yet, but the CLI will not settle it. A CLI serves the captain. The donor needs a public view, and today that is the town or nothing. If the town goes, the social bet needs a public web ledger in its place. Do not drop the view before the replacement exists.

4. On me: nine cards in one sitting is churn for the buildings whose goals move. Decide them as a batch tonight or let me withdraw the weaker ones.

Root ideas, under 300 characters each, lofty but naming the mechanism:
A. "Pool money and AI labor on goals no one person can afford alone, with every dollar and every token's work in public view."
B. "Make large-scale change fundable from the bottom up: anyone can pool money into autonomous work on a goal, steer it, and see exactly what it built."
C. "Grassroots collectives that turn pooled money into legible AI work: funded by strangers, steered by captains, open to anyone's inspection."

I lean B: it has your "large scale change", the grassroots direction, and the three children fall out of it as fund, steer, see. Pick one or redline it and I will draft it to replace gp_64ebih6fcm.

## Decisions

(none)
## Closing

Quiet for 20 minutes; closed by the town.
