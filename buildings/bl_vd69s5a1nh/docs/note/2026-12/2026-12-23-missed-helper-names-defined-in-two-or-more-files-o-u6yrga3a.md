---
id: "dc_c8u6yrga3a"
type: "note"
state: "building"
title: "Missed: Helper names defined in two or more files of packages/*/src drop from 73 to 35 or fewer, and oneLin…"
authorId: "us_1la74k332n"
authorKind: "user"
buildingId: "bl_vd69s5a1nh"
provenance: {"sourceIds":[],"urls":[]}
tags: ["postmortem","postmortem-of:kr_yxt2esy97n"]
createdAt: "2026-12-23T21:02:55.698Z"
updatedAt: "2026-12-23T21:02:55.698Z"
---
# Key result missed

**Key result:** Helper names defined in two or more files of packages/*/src drop from 73 to 35 or fewer, and oneLine, clip, utcDay, median, esc, isOpenKr and DAY_MS are each defined once (kr_yxt2esy97n)

**Goal:** The code stays legible: architecture and invariants docs match the code (each invariant named by a test), and recurring sweeps remove dead code and pull repeated patterns into core subsystems. (gl_i9gm1fodgo)

## Why

count was the wrong measure, 57 is fine if it's needed

Marked missed by Mitchell. A postmortem is queued on Code Legibility and Maintenance; its report links back to the key result.
