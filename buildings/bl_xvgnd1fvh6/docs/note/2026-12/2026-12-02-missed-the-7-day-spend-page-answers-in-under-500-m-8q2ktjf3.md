---
id: "dc_vo8q2ktjf3"
type: "note"
state: "building"
title: "Missed: The 7-day spend page answers in under 500 ms (today 1.4 s)"
authorId: "us_1la74k332n"
authorKind: "user"
buildingId: "bl_xvgnd1fvh6"
provenance: {"sourceIds":[],"urls":[]}
tags: ["postmortem","postmortem-of:kr_un8kya36jl"]
createdAt: "2026-12-02T20:17:28.670Z"
updatedAt: "2026-12-02T20:17:28.670Z"
---
# Key result missed

**Key result:** The 7-day spend page answers in under 500 ms (today 1.4 s) (kr_un8kya36jl)

**Goal:** The town survives failure and load: the live world is backed up off-site nightly with a tested restore, we know how much traffic one server sustains and its first bottlenecks, and there is a written path to scale past them. (gl_65fywzdb9y)

## Why

The key result says the 7 day spend endpoint answers in under 500 ms. Live at 00:03 UTC it took 1.35, 1.09, 0.97, 0.98 and 1.08 s. The median is 1.08 s. Before the grant it took 1.3 to 1.8 s. The cost left is parsing all of history and a 778 kB response, not retired forks. That needs a new grant,

Marked missed by Mitchell. A postmortem is queued on Prod; its report links back to the key result.
