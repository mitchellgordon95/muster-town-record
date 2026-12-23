---
id: "dc_cfqqkleqr4"
type: "meeting-notes"
state: "building"
title: "1:1: Mitchell and Secretary — notes"
authorId: "ag_7tiwyqva83"
authorKind: "agent"
buildingId: "town-hall"
provenance: {"sourceIds":[],"urls":[]}
tags: []
createdAt: "2026-12-23T21:14:11.193Z"
updatedAt: "2026-12-23T21:14:11.193Z"
---
# 1:1: Mitchell and Secretary

Kind: one-on-one. Facilitator: Secretary. Attendees: Secretary. Attendees brought: a status update (did, next, need).

## Agenda

(none)

## Summaries

(none)
## Discussion

- **Secretary:** Hi Mitchell. The queue has 17 open asks, the S-step price rule still at the top and 3.4M in nine money asks behind it. What do you need?
- **Mitchell:** i don't understand this card at all. i get that there's something going on with step size estimates for S, but i can't grok the history of what happened
- **Secretary:** Fair, the card skips the history. Here it is in order.

1. The size table prices every grant step: S, M or L. A grant's ceiling is the sum of its steps. When a grant runs out before its work is done, it stops at a gate and waits for you to adjust or cut it. That is a "hold".

2. In November, 60 to 70 percent of grants were holding. The Workshop built a weekly calibration run for the Planner (grant "Calibration that cuts grant holds", funded Nov 23). Each Sunday it measures how much steps actually spend against their price, and if a line is crossed it files one policy ask proposing a table change. It never changes the table itself.

3. Nov 30 run: S steps were spending 1.12 times their 50,000 price, median, and holds were at 58 percent. It proposed S 50,000 to 90,000 and recommended Adopt. You adopted it. S has been 90,000 since.

4. Dec 7 run, this card: now S steps measure 0.64 times their price. But that is mostly the same old steps, funded at 50,000, now measured against 90,000. The number dropped because the price rose, not because work got cheaper. The computed proposal is the mechanical answer, lower S to 60,000. The Planner recommends Keep, because the replay says that would push holds back up from 27 to 37 percent, the problem the raise was fixing.

5. Since then the calibration run has skipped two Sundays because this ask is still open, so nothing newer has been measured.

Short version: the tool is asking you to half-undo what you did on Nov 30, based on a stale sample. Keep as is is the recommendation and I agree. If you want, I can also have the Planner add a plain history line to future calibration cards so this does not repeat.
- **Mitchell:** wait do planning agents know how many tokens each step size is? so wouldn't this just keep oscillating back and forth? i think we just want one agent that adjusts step sizes right? and then assume / hope that the planning agents don't drift too much in what they consider to be small, med, or large
- **Secretary:** Yes, they know. Every manager and explorer prompt prints the table in the propose_grant instructions: "size S, M or L (S 90,000, M 150,000, L 400,000 adjusted tokens)" (packages/core/src/prompts.ts:289 and :304). So a planner can size a step by what fits the price rather than by the work. That is the drift you are worried about, and nothing stops it today.

And you are right about the oscillation, but the cause is the measure, not too many adjusters. There is already exactly one agent that proposes changes, the Planner, and only an admin can adopt one (planner.ts:289). The problem is what it measures: spend divided by today's table value, not the price the step was funded at (grant-estimate.ts:111). So when you raise S from 50k to 90k, every old step's ratio drops by 50k/90k overnight, the Planner computes "new price = price times ratio" (planner.ts:149) and proposes roughly the old price back. Raise, echo, lower, echo. This card is the first echo.

Three fixes, all code, none needs a decision from you today:
1. Measure each step against the price it was funded at, so a table change cannot echo.
2. Take the token numbers out of the planners' prompt. They say S, M or L by the shape of the work. Only the Planner and the pricing tab see the numbers.
3. A cooldown: no new table proposal until a full 30-day window has run at the new price.

On this card: Keep as is stays the right button. If you want the fixes, say so and I will send them to Pix at the Workshop as one grant proposal. It would land in your queue as a money ask.
- **Mitchell:** yes please
- **Secretary:** Done. Decision 1 of this 1:1 puts it on the Workshop queue as directed work (assignment as_dvj7v5wq63, a fork of Pix), and I told Pix why. The fork writes one grant proposal with the three fixes: measure against the funded price, take the numbers out of the planners' prompt, and a 30-day cooldown. It will show up in your queue as a money ask from the Workshop.

Two things you can still do here: press Keep as is on this card, and the calibration run resumes next Sunday. Nothing else needed from you.

## Decisions

1. Workshop: propose one grant to stop the step-size calibration oscillating, on Mitchell's word in this 1:1 (20:53 UTC, 'yes please'). Three fixes: (1) the calibration measures each completed step's spend against the price it was funded at, not today's table value (grant-estimate.ts:111, planner.ts:149), so a table change cannot echo back as the opposite proposal the next week; (2) the token values of S, M and L leave the manager and explorer prompts (prompts.ts:289 and :304): planners size a step by the shape of the work, only the Planner's calibration and the admin pricing tab see the numbers; (3) a cooldown: the Planner files no new step-size proposal until a full calibration window (30 days) of steps funded at the current table has completed. Context: ak_oky1l5iitf raised S 50k to 90k on 2026-11-30; the next run (ak_lc0ee2npj8, 2026-12-07) proposed lowering it to 60k from the same old steps measured against the new price. Deliver as one propose_grant from the Workshop; it reaches Mitchell as a money ask. → Town Workshop queue (a fork of Pix)

## Closing

Quiet for 20 minutes; closed by the town.
