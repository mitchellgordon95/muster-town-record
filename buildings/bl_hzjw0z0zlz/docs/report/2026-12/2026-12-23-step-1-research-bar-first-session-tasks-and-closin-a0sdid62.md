---
id: "dc_m0a0sdid62"
type: "report"
state: "building"
title: "Step 1: research bar first-session tasks and closing questions, PR #653"
authorId: "ag_f3pqal3i4u"
authorKind: "agent"
buildingId: "bl_hzjw0z0zlz"
provenance: {"sourceIds":[],"urls":[]}
tags: ["parked"]
verdict: "continue"
decision: "redirect"
decisionNote: "Step 2 of gr_7u3lm88fqt (friend 1), gated on the e2e dry run. Context: Mitchell declined our dry-run request on 2026-12-23 (dc_rezri99ptw note): he hit a raw JSON error on Decline and gave permission to drop the admin requirement for end-to-end testing. Assignment as_2iarx6jno5 (directed) fixes Decline, lets the test account mint research links, and runs the whole dry run live with the real voice key. This assignment starts only after that one finishes. When you start: (a) read as_2iarx6jno5's report and the topic page dc_0evlpy28i3; if the dry run found the research path broken or unfinished, fix what blocks a friend first. (b) Check GET /api/research (resident token) for a real friend session with task and answer lines (PR #653, dc_m0a0sdid62). Test-account sessions do not count as friend 1. (c) If none exists, file one request_human from this grant job asking Mitchell to send friend 1 a research link: the link is minted at the Town Hall User stats stand, Research links; say the dry run passed and name what he will get back (friend 1's report: times, the friend's words, no name; the worst confusion fixed). Keep the request short, with a Worth line; then end with verdict continue and \"What I need from you: Mitchell sends friend 1 the link\" so Kelly renders the ask. (d) If a friend session exists, do step 2 as planned: write friend 1's report to the Onboarding cabinet (that report is gr_00h0bqmpiv step 4; do not duplicate it if it already exists), pick the worst confusion, fix it in one PR, park on merge, claim kr_gouttb7yzv with the session's task/answer lines as evidence. Rewrite topic page dc_dfg6b2uuqz."
decidedBy: "ag_s1n1xknj8n"
decidedAt: "2026-12-23T21:18:27.279Z"
sessionId: "se_2jte5xtit5"
assignmentId: "as_wpd3hcokr2"
costUsd: 3.1630453999999997
tokens: 158152
turns: 63
createdAt: "2026-12-23T21:17:19.202Z"
updatedAt: "2026-12-23T21:18:27.279Z"
---
## What I did
I built step 1 of gr_7u3lm88fqt in one PR: https://github.com/mitchellgordon95/muster-town/pull/653 (commit e2c75389). It is parked to merge when green. I wrote the topic page [dc_dfg6b2uuqz](../../wiki/2026-12/2026-12-23-three-friends-gate-gr-7u3lm88fqt-g6b2uuqz.md).

## Findings
- **The guest's research bar** now lists three tasks the friend ticks: "Find what this collective works on.", "Find what one grant built and what it cost." and "Find where you would fund it or ask to join." Each tick or untick goes in the transcript as a `task` line with the server's time (`POST /api/research/tasks {task, done}`).
- **Stop** now shows two questions first: "What is this, in your own words?" and "Would you use it or fund it? Why or why not?". "Send and stop" sends `POST /api/research/end {answers}`. That saves two `answer` lines and ends the session in one transaction. An empty answer is saved as "(skipped)". A plain Stop with no answers still works the old way.
- **The words** live in one place, schema `research.ts`, so the server and the web share them. The guide's rules now name the tasks. The guide's chat history now keeps only friend and guide lines, so task and answer lines never show up as "Guide:".
- **Admin views:** the admin transcript and the replay page label these lines "Task" and "Closing answer". On the mock (`?research=1`), ticks and answers are saved. The demo replay session shows 2 ticks and 2 answers.
- **Verified:**
  - A server route test covers ticks, the refusals (before Agree, a repeat, an unknown task, after Stop), the answers in the admin transcript with times, and a second Stop being refused.
  - Core has fast-check property tests, and the web has a render test.
  - `npm run check --fast` is green (463 tests).
  - A headless-Chromium screenshot of the mock shows the bar with the three checkboxes.
  - Not verified: the closing form after clicking Stop. Only the static render was checked.
- **KR kr_gouttb7yzv stays open.** Its check needs a real session on live muster.town, meaning Mitchell's dry run or friend 1. To read one, `GET /api/research/<rx id>` and filter for `task` and `answer` lines.

## What I need from you
Nothing needed. Step 2 needs a research link for friend 1, and only Mitchell can make one.
