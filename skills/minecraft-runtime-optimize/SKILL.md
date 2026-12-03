---
name: minecraft-runtime-optimize
description: Reduce Minecraft mod CPU work, allocation, network traffic, and rendering cost using measured changes that preserve gameplay. Use for mod lag, tick-time, memory churn, or lightweight runtime scripting. Includes Lisp interpreter optimization and reproducible before/after validation.
---

# Minecraft Runtime Optimize

Optimize the requested mod with small, measured changes. Preserve gameplay, server authority, compatibility, and validation. This is a reusable method, not a requirement to repeat the example patch. Do not assume Lisp itself is the bottleneck.

## Authorization and scope

Follow the user's request and existing authorization. A clear request to optimize authorizes relevant inspection, local fixes, and focused checks; do not ask again. Commit, push, install, or change unrelated repositories only when authorized. Preserve unrelated edits. Read applicable AGENTS.md files and inspect Git status before editing. Use one agent unless delegation is explicitly requested.

Identify the actual repository location and remote; do not create a similarly named duplicate because a supplied path is missing. If the intended repository is unambiguous, explain the resolved path. Ask when multiple plausible targets remain.

## 1. Establish a baseline

1. Read manifests, Gradle configuration, loader metadata, entry points, existing tests, and relevant companion-mod hooks. Record Minecraft, loader, Java, and dependency versions from the repository.
2. Find the concrete trigger: idle ticks, many mobs, weapon hits, particles, chunk changes, joins, or script reload. Trace the executed path before changing it.
3. Choose a metric: server tick duration, CPU samples, allocated bytes, packet count/size, render CPU time, or startup time. Distinguish disk size from runtime cost.
4. Run relevant existing checks before editing. Save the baseline revision and exact measurement command. Use isolated temporary build directories and disposable worlds; do not test on a real player world.

Start with `rg --files` and targeted `rg -n` searches. Examples of useful search terms include `TickEvent`, `getEntitiesOfClass`, `getAllEntities`, `sendTo`, `new HashMap`, `parse`, and `reload`. A match is a lead, not proof of a bottleneck.

## 2. Find redundant work

| Area | Investigate | Candidate improvement | Behavior to preserve |
| --- | --- | --- | --- |
| Tick handlers | Work repeated while state is unchanged | Early exits, event-triggered updates | Cooldowns, timing, side effects |
| Entity searches | Repeated overlapping scans, whole-world traversal | Bounded spatial queries, reuse within the same operation | Filtering, ordering, target changes |
| Allocation | Collection copies, temporary vectors/objects in hot paths | Retain immutable data, pre-size known collections, remove copies | Ownership, nulls, mutation isolation |
| Networking | Identical snapshots sent repeatedly | Change detection with initial/forced synchronization | Reconnect, respawn, dimension changes, protocol |
| Rendering | Recomputed geometry, invisible faces, excessive particles | Precompute stable geometry, batch compatible work | Transparency, blend order, appearance |
| Scripting | Re-parsing, rebuilding environments per evaluation | Parse at reload, separate constants from live inputs | Sensor precedence, script isolation, validation |

Select a bounded candidate with evidence. Do not lower AI frequency, view distance, effect counts, or search radius silently: these can change gameplay. Do not remove files merely because text searches find no references; registries, reflection, resource names, and loader conventions can use them dynamically.

## 3. Optimize runtime Lisp or expression evaluation

Read [the worked example](references/lisp-environments.md) when touching interpreter environments.

- Separate parsing/loading from evaluation. Parse once per load/reload when possible; never cache expressions beyond their resource lifetime without invalidation.
- Check whether environments must be mutable. Shared read-only constants plus per-call sensor lookup can replace a merged map only if variable resolution and allowed expressions support it.
- Preserve key precedence and the distinction between a missing key and an explicit null. Avoid `getOrDefault`-style rewrites that accidentally change the intended semantics.
- Keep constants isolated by script/configuration instance. Do not share mutable globals across mobs, worlds, owners, or reload generations.
- Do not reuse a single mutable scratch map across overlapping or reentrant calls. Do not remove copies that provide required isolation.
- Retain parser checks, expression allowlists, numerical bounds, fallback behavior, and warning limits. Add execution/depth/work limits when introducing user-programmable control flow or expensive actions; do not expand the language as part of a small optimization.
- For entity or block actions, bound spatial work and chain depth. Folder or addon separation alone does not reduce the algorithm's runtime cost.

## 4. Verify behavior and benefit

Add focused behavioral checks for the changed boundary. For environments, cover immutable caller maps, unchanged caller state, current sensor values, constant shadowing including null, successive calls, separate script instances, reload isolation, invalid scripts, and existing fallback behavior. For other optimizations select equivalent boundaries, such as cache invalidation and initial/forced network updates.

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
