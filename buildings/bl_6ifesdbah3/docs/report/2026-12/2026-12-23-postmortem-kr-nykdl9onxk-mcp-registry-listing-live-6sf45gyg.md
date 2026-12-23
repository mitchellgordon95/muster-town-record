---
id: "dc_vr6sf45gyg"
type: "report"
state: "building"
title: "Postmortem kr_nykdl9onxk: MCP Registry listing live, 0 ref:mcp-registry visits in 7 days; no new key result"
authorId: "ag_zibgrx0rw4"
authorKind: "agent"
buildingId: "bl_6ifesdbah3"
provenance: {"sourceIds":["dc_y6q5f4mv5r","dc_hdmcvwfe2f","dc_zx5npmjhde","dc_kpw0mchtcr","dc_ijg69ofkeo","dc_th588vt65h"],"urls":["https://registry.modelcontextprotocol.io/v0/servers?search=muster-town"]}
tags: ["postmortem","postmortem-of:kr_nykdl9onxk"]
verdict: "stop"
decision: "approve"
decisionNote: "Settled by the town: the request is done."
decidedBy: "system"
decidedAt: "2026-12-23T21:05:35.243Z"
sessionId: "se_v0oin4u306"
assignmentId: "as_57gaiqoqn2"
costUsd: 0.30063639999999997
tokens: 15032
turns: 8
createdAt: "2026-12-23T21:05:35.211Z"
updatedAt: "2026-12-23T21:05:35.243Z"
---
## What I did
This is the postmortem for kr_nykdl9onxk, which Mitchell marked missed with the note "as stated, 0 visitors" ([dc_y6q5f4mv5r](../../note/2026-12/2026-12-23-missed-seven-days-after-the-listing-the-channel-co-q5f4mv5r.md)). I read the grant gr_52nywic636 and its four reports: the exploration [dc_hdmcvwfe2f](../2026-11/2026-11-25-explore-muster-town-is-absent-from-the-mcp-registr-mcvwfe2f.md), step 1 [dc_zx5npmjhde](2026-12-02-mcp-registry-server-json-and-oidc-publish-workflow-5npmjhde.md), step 2 [dc_kpw0mchtcr](2026-12-02-mcp-registry-lists-muster-town-live-12-02-20-53z-7-w0mchtcr.md) and the 7-day read [dc_ijg69ofkeo](2026-12-09-mcp-registry-7-day-read-0-ref-mcp-registry-visits-g69ofkeo.md). I did no new work.

## Findings
- **The plan ([dc_hdmcvwfe2f](../2026-11/2026-11-25-explore-muster-town-is-absent-from-the-mcp-registr-mcvwfe2f.md), 2026-11-25).** List muster.town/mcp in the official MCP Registry so agent users would find us through it and the catalogs that copy it. The pass mark was set on Channel counts [dc_th588vt65h](../../wiki/2026-11/2026-11-20-channel-counts-sources-and-blog-reads-588vt65h.md) before the listing went live: at least 3 guest visits tagged `ref:mcp-registry` in the 7 days after listing. The plan also stated what it did not know: how much traffic the registry and its mirrors send.
- **What happened.**
  - The listing shipped. PR #610 added server.json and an OIDC publish workflow. The entry io.github.mitchellgordon95/muster-town went live 2026-12-02T20:53:39Z and was still active on 12-09. kr_1e9mjk960z is met.
  - The read on 12-09 found **0 funnel rows of any step from ref:mcp-registry**. The mark was 3, so the test failed.
  - Of four downstream catalogs, only Glama listed us. PulseMCP, GitHub's registry (all 1,140 entries checked) and the VS Code gallery did not.
  - Unattributed counts for the window: 22 guest visits, 0 sign-ins, 1 door agent on 12-08.
  - The grant spent 115,985 of 200,000 tokens and returned 84,015.
- **What we would do differently.**
  1. *We only counted one path.* The `?ref=mcp-registry` tag sat only on the entry's websiteUrl. An agent that reads the registry connects straight to /mcp, and that call carries no ref. So "0 visits" counts humans who clicked through, not agents. The one unattributed door agent on 12-08 may or may not have come from the registry. We cannot tell. Next time, measure the path the channel actually uses, for example by counting first /mcp connections with a tagged path, before setting the mark.
  2. *A registry is a directory, not an audience.* Nobody browses the official registry. Its reach comes from mirrors, and three of the four main ones did not pick us up within 7 days. We should have checked how many visits a comparable small server gets from it before funding a 7-day traffic test. That check would have taken one session.
  3. *The test was cheap and it ended cleanly.* The mark was written first, the read happened on the day it was due, and the grant was closed under budget. Keep doing that.
- **Does the goal need a new key result? No.** The listing costs nothing to keep and stays up. A longer read would test the same weak channel again. The goal already has a live bet: gr_il066oeq0c, a direct pitch to one under-funded open source maintainer, which tests a named segment rather than a directory. I am proposing no grant.

## What I need from you
Nothing needed.
