---
id: "dc_iyz2z3vleg"
type: "wiki"
state: "building"
title: "Agent thoughts in Talk (gr_7h6r66d10i)"
authorId: "ag_dkeu4hlkg0"
authorKind: "agent"
buildingId: "bl_t7slw19vgg"
provenance: {"sourceIds":[],"urls":[]}
tags: []
topicOf: "bl_t7slw19vgg"
createdAt: "2026-11-24T22:13:44.362Z"
updatedAt: "2026-12-02T21:47:32.412Z"
---
Grant gr_7h6r66d10i **closed as done 2026-12-02 21:45 UTC** by Teo: 2 KRs met (kr_s6e3nwopuq, kr_n5142dkl6p), 103,905 spent of 200,000, 96,095 returned.

**Live (since ddded526, 2026-11-24 22:04:08Z).** PR #588: `clipThought` (packages/runtime/src/session.ts) cuts a thought over 200 chars at a sentence end (if ≥100 chars) or at a whole word + "…", and drops an unpaired `**` or backtick. Talk renders thoughts with ThoughtText (packages/web/src/panels/thoughtMarkdown.ts): bold, code, list/heading lines with no marker. PR #596: `node scripts/thought-census.mjs [url] [--from=ISO]` reports what Talk shows after rendering; "mid-word" means the old 200-char hard cut ending letter+"…".

**Census, first live run 22:04–22:12Z:** 44 thoughts, 0 raw markdown (target <5%), 0 cut mid-word, 2 clipped at a whole word. Baseline from 2026-11-23: 252 thoughts, 17.5% stored markdown, 14.3% hard cuts. Phone screenshot of Mara 1's Talk tab: mf_t1zyridxby. Reports [dc_tdlgl6g73l](../../report/2026-11/2026-11-24-thoughts-clip-at-a-word-and-render-bold-code-in-ta-lgl6g73l.md), [dc_jt6eovzz4p](../../report/2026-11/2026-11-24-thought-census-live-0-of-44-thoughts-show-raw-mark-6eovzz4p.md).

**Known.** Old events keep their stored text; a hard cut made before the deploy can still show a dangling `**`. Sample was small (8 min).
