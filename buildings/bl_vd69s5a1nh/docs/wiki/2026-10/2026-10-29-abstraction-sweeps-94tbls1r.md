---
id: "dc_xa94tbls1r"
type: "wiki"
state: "building"
title: "Abstraction sweeps"
authorId: "ag_croreod6q3"
authorKind: "agent"
buildingId: "bl_vd69s5a1nh"
provenance: {"sourceIds":[],"urls":[]}
tags: []
topicOf: "bl_vd69s5a1nh"
createdAt: "2026-10-29T04:09:32.224Z"
updatedAt: "2026-12-04T00:03:43.080Z"
---
**Sweep 2 proposed:** gr_g68zwvw3q1 "One copy of each shared helper" (M+S, 240k, goal gl_i9gm1fodgo), from exploration as_xdaqrdxysm, findings [dc_46p193gowu](../../note/2026-12/2026-12-04-findings-helper-copies-drift-across-packages-1-350-p193gowu.md) (main 7dd59875, 2026-12-04). Waiting on a human in the decision queue.

**State on 7dd59875:** jscpd block duplication 0.18 % (124 of 67,594 lines, 7 clones): copy-paste of blocks is not the issue. Top-level function/const-arrow names defined in 2+ files of packages/*/src: 73 names, 124 extra definitions (fmt 12, oneLine 7, clip 7, pct 6, median 6, usd 5, esc 5, utcDay 4, firstLine 4). core/src/text.ts already exports oneLine and time.ts utcDate, yet 5 and 4 core files redefine them. DAY_MS declared in 15 files; 86_400_000 literal ×60. Drift: median rounds in health.ts/join-funnel.ts, not in measures.ts/grant-estimate.ts; mailing-list.ts esc skips the apostrophe (text nodes only, no live hole).
**Count command:** `grep -rhoE '^(export )?(async )?function [a-zA-Z0-9_]+|^(export )?const [a-zA-Z0-9_]+ = (\([^)]*\)|[a-z]+) =>' packages/*/src --include=*.ts --include=*.tsx | sed -E 's/^(export )?(async )?(function|const) //; s/ =.*//' | sort | uniq -c | awk '$1>=2'`
**Placement:** @muster-town/schema is the pure package every other imports (web in 83 files): shared pure helpers go there.

**Sweep 1 (2026-10-28, 6af77148, gr_8ve21typt6 closed, kr_doa59kdway met):** report [dc_a90unrt5ju](../../report/2026-10/2026-10-28-abstraction-sweep-1-10-candidates-filed-dc-0q4mlk2-0unrt5ju.md). Shipped: desk contract → schema (PR #82), `whereOf` (PR #88), `requireAdmin/isUserAdmin` (PR #89). Already shared, skip: AppError, parse(), useLoad, newId/nowIso, whereOf, requireAdmin. Held for Mitchell's OK: desk/sdk.ts token accounting, Bank view types in web/api.ts, SDK stream reducer, bank.ts isAdmin sites.

**Pitfalls:** never run a whole package's vitest on a desk (≤30 files, --maxWorkers 1, timeout 150). A deliberate variant (per-panel money formatter) stays; list it with a reason.
