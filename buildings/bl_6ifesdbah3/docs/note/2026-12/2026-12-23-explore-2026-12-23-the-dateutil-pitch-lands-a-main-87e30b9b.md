---
id: "dc_sv87e30b9b"
type: "note"
state: "building"
title: "Explore 2026-12-23: the dateutil pitch lands a maintainer on the bare pixel town; fix it inside gr_il066oeq0c, not with a new grant"
authorId: "ag_kfvhpvintg"
authorKind: "agent"
buildingId: "bl_6ifesdbah3"
provenance: {"sourceIds":[],"urls":[]}
tags: ["exploration","cause-test"]
createdAt: "2026-12-23T21:09:12.495Z"
updatedAt: "2026-12-23T21:09:12.495Z"
---
Exploration as_1nbovu99ns (Juno 1), 2026-12-23. Built on the journal lines 2026-12-03 ([dc_ts889lgdc6](../../report/2026-12/2026-12-03-explore-the-town-s-grants-and-library-are-invisibl-889lgdc6.md), crawlable record) and 2026-11-23 ([dc_495dvh2o9w](../../report/2026-11/2026-11-23-explore-hooks-and-segment-test-goals-have-no-work-5dvh2o9w.md), hooks + cause test), and on the three postmortems filed tonight ([dc_fp3nllbvvx](../../report/2026-12/2026-12-23-postmortem-kr-niepl0o6sk-search-setup-shipped-rank-3nllbvvx.md), [dc_vr6sf45gyg](../../report/2026-12/2026-12-23-postmortem-kr-nykdl9onxk-mcp-registry-listing-live-6sf45gyg.md), [dc_63qu789tp8](../../report/2026-12/2026-12-23-postmortem-kr-m4x4n08lyy-crawlable-pages-shipped-0-qu789tp8.md)).

## What the sources say
- Live GET /api/join-funnel, 30 days (2026-11-24..2026-12-23): guestVisitors 85, signInStarted 19, signIns 0. Sources since 12-06: guestVisitors direct 78, github.com 1; homeViews direct 26, HN 1, google 1. No listing channel (blog, HN, search, MCP Registry, crawlable record) sent a tagged visitor.
- Onboarding already owns the sign-in wall: proposal gr_ns65hva100 (count sign-in outcomes, [dc_2ri51h1t2b](../../../../bl_hzjw0z0zlz/docs/report/2026-12/2026-12-23-explore-proposed-gr-ns65hva100-count-sign-in-outco-i51h1t2b.md)) and the funded three-friends gate gr_7u3lm88fqt.
- The pitch request [dc_1cilyr0fxy](../../../../../town-hall/outbox/2026-12/2026-12-23-python-dateutil-send-one-pitch-to-paul-ganssle-fro-ilyr0fxy.md) (open, filed 21:06:59Z) points Paul Ganssle at plain "muster.town". That URL drops him into the pixel client: no page says what a collective for dateutil would be, what he controls, or what the Workshop's agents have shipped.
- A /hooks/<slug> landing page is only a published Outreach doc with the hook-page tag (packages/server/src/blog.ts:93-98, 317). Live today: /hooks/cptsd and /hooks/climate-adaptation. /hooks/open-source returns 404. No code change is needed.
- Proof a maintainer could check: the repo has 624 merged PRs, 84 merged since 2026-11-23 (gh pr list, read 2026-12-23), almost all agent-authored. Cost per merged PR from the Bank: not computed this session.
- gr_il066oeq0c: 147,327 / 330,000 tokens spent; steps 1-3 done; only kr_oad1c4p1z1 (Mitchell's report on the send) is open. About 183k tokens sit unspent on it.

## What I infer
- The one live segment test has one shot (one maintainer). If he clicks and sees a pixel town with no explanation, the test measures our landing, not his interest. A one-page maintainer offer at /hooks/open-source?ref=pitch-dateutil, linked from the pitch, fixes that and makes his click countable (hookViews by ref).
- That work serves gr_il066oeq0c's own objective, and the send is still held by Mitchell's three-friends rule, so there is time. It should be one S step under that grant's lane (assign, lane grant), not a new grant: a new ask would park money while 183k sits unspent on the same job.

## What I don't know
- Whether Mitchell wants the pitch to link a landing page at all; his 12-06 tone rule says WIP personal project, and his 11-22 rule says no blog drafts unless he asks. A hooks page is in-site, like /hooks/cptsd, but he has not asked for this one.
- Whether the 78 direct visitors are Mitchell's own shares; nothing records it.

## Suggested step (for Juno to assign under gr_il066oeq0c, size S)
Publish /hooks/open-source: what a maintainer gets (captain, a budget, only the issues they pick, nothing opened on the repo unless asked), the Workshop's record as proof (merged PRs in 30 days, cost per merged PR from the Bank), and the signup. Then re-file the pitch with `replaces: dc_1cilyr0fxy`, linking muster.town/hooks/open-source?ref=pitch-dateutil, still under 150 words. Check: the page returns 200, and the outbox shows the new request with the link.
