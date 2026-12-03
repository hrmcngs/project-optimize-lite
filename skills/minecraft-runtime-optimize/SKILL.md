---
name: minecraft-runtime-optimize
description: Reduce Minecraft mod CPU work, allocation, network traffic, and rendering cost using measured changes that preserve gameplay. Use for mod lag, tick-time, memory churn, and reproducible before/after validation.
---

# Minecraft Runtime Optimize

Optimize the requested mod with small, measured changes. Preserve gameplay, server authority, compatibility, and validation. Identify the bottleneck from the actual execution path and measurements.

## Authorization and scope

Follow the user's request and existing authorization. A clear request to optimize authorizes relevant inspection, local fixes, and focused checks; do not ask again. Commit, push, install, or change unrelated repositories only when authorized. Preserve unrelated edits. Read applicable AGENTS.md files and inspect Git status before editing. Use one agent unless delegation is explicitly requested.

Identify the actual repository location and remote; do not create a similarly named duplicate because a supplied path is missing. If the intended repository is unambiguous, explain the resolved path. Ask when multiple plausible targets remain.

## 1. Establish a baseline

1. Read manifests, Gradle configuration, loader metadata, entry points, existing tests, and relevant companion-mod hooks. Record Minecraft, loader, Java, and dependency versions from the repository.
2. Find the concrete trigger: idle ticks, many mobs, weapon hits, particles, chunk changes, joins, or resource reload. Trace the executed path before changing it.
3. Choose a metric: server tick duration, CPU samples, allocated bytes, packet count/size, render CPU time, or startup time. Distinguish disk size from runtime cost.
4. Run relevant existing checks before editing. Save the baseline revision and exact measurement command. Use isolated temporary build directories and disposable worlds; do not test on a real player world.

Start with `rg --files` and targeted `rg -n` searches. Examples of useful search terms include `TickEvent`, `getEntitiesOfClass`, `getAllEntities`, `sendTo`, `new HashMap`, and `reload`. A match is a lead, not proof of a bottleneck.

## 2. Find redundant work

| Area | Investigate | Candidate improvement | Behavior to preserve |
| --- | --- | --- | --- |
| Tick handlers | Work repeated while state is unchanged | Early exits, event-triggered updates | Cooldowns, timing, side effects |
| Entity searches | Repeated overlapping scans, whole-world traversal | Bounded spatial queries, reuse within the same operation | Filtering, ordering, target changes |
| Allocation | Collection copies, temporary vectors/objects in hot paths | Retain immutable data, pre-size known collections, remove copies | Ownership, nulls, mutation isolation |
| Networking | Identical snapshots sent repeatedly | Change detection with initial/forced synchronization | Reconnect, respawn, dimension changes, protocol |
| Rendering | Recomputed geometry, invisible faces, excessive particles | Precompute stable geometry, batch compatible work | Transparency, blend order, appearance |

Select a bounded candidate with evidence. Do not lower AI frequency, view distance, effect counts, or search radius silently: these can change gameplay. Do not remove files merely because text searches find no references; registries, reflection, resource names, and loader conventions can use them dynamically.

## 3. Preserve state and cache boundaries

- Reuse stable calculations only while their inputs remain valid. Include world, dimension, tick, configuration, and resource generation in cache keys or invalidation when relevant.
- Keep caches bounded and clear world-owned state when the world unloads. Test reconnects and resource reloads where they affect cached values.
- Preserve object ownership and mutation isolation when removing collection copies. Do not share mutable scratch state across overlapping or reentrant calls.
- Keep server decisions on the server. Network change detection must still send initial state and forced resynchronization when required.
- Bound entity and block work without silently changing targeting or gameplay. Splitting code into a separate addon alone does not reduce runtime cost.

## 4. Verify behavior and benefit

Add focused behavioral checks for the changed boundary: cache invalidation, unchanged caller-owned data, world isolation, unload/reload, target selection, or initial/forced network updates as applicable. Compare the same gameplay inputs before and after the change.

Measure baseline and candidate with identical inputs, runtime, JVM flags, and build settings. Warm up each process, use multiple samples, check result correctness, and report variation. Record allocation separately from elapsed time; timing is sensitive to JIT, GC, machine load, and test order. Use repeated fresh JVM processes and alternate baseline/candidate order if making a timing claim. Do not assert timing thresholds in regression tests.

A microbenchmark proves a local property, not an FPS or server TPS gain. Measure representative in-game scenarios before claiming end-to-end improvement. Where feasible compare standalone and relevant supported companion-mod configurations using disposable instances. Compilation does not prove runtime, multiplayer, or dedicated-server compatibility.

Revert changes that do not reduce the target cost unless they have a separately justified benefit. Never trade away authentication, input validation, authority checks, resource limits, or isolation for speed.

## 5. Finish with precise evidence

Run focused tests, relevant existing regressions, and the available build. Inspect the final diff for unintended behavior, dependencies, generated assets, or sensitive data. State:

- What redundant work was removed and why semantics remain intact.
- Baseline/candidate metrics, exact command, inputs, revision, runtime, and measurement limits.
- Checks passed, failed, or unavailable; separate baseline failures from regressions.
- Untested in-game and companion-mod combinations.

When authorized, commit the reviewed files and push normally. Fetch first and integrate remote changes without overwriting others; do not force-push. If permission or network restrictions block an action, report the actual blocker and complete independent work. Never report a push as successful without confirming it.
