# Worked example: remove per-evaluation environment copies

## Recognize the pattern

A Minecraft mod evaluates a small Lisp expression for a companion's damage, cooldown, targeting, and element decisions. Parsing already happens at resource reload. Each rule evaluation nevertheless creates a new `HashMap`, copies about two dozen constants, and then inserts the current sensor values.

```java
Map<String, Object> environment = new HashMap<>(constants);
environment.putAll(sensors);
return interpreter.eval(expression, environment);
```

This allocates map storage and entries on every evaluation. Moving parsing is not the fix: it is already outside the hot path.

## Prove the replacement is valid

Inspect the interpreter and expression validator. In this example:

- Symbol lookup first checks `env.containsKey(name)`, then reads `env.get(name)`; only an absent binding falls back to interpreter globals.
- Each loaded script owns its interpreter.
- Rule validation permits only numeric/boolean expressions and pure registered operations. It rejects `define`, `let`, and unknown functions in rules, so evaluation does not mutate sensor maps or constants.
- Constant definitions are evaluated during loading, in order, before publishing the script.

These properties permit loading constants into that interpreter once:

```java
// At the end of successful parsing, after all definitions are resolved:
script.constants.forEach(script.interpreter::setVariable);

// On each evaluation:
return interpreter.eval(expression, sensors);
```

A sensor value continues to override a constant, even when the value is null. Globals remain private to the loaded script. Loading a replacement script creates a fresh interpreter, so removed definitions do not survive reload. Numeric checks, errors, and fallback behavior remain unchanged.

Do not apply this transformation if the interpreter shares globals, writes to the environment, allows rule-side variable definitions, or resolves variables differently. Choose an appropriate immutable layered environment or retain copies instead. Do not treat source inspection as proof of arbitrary concurrent safety.

## Behavioral verification

Compare defaults and custom rules, then test:

1. A read-only sensor map evaluates successfully and remains unchanged.
2. A sensor binding shadows a constant, including explicit null.
3. Removing that binding on the next call restores the constant.
4. A second loaded script with different constants does not affect the first.
5. Removed overrides and rules disappear after reload.
6. Invalid expressions, nonfinite results, and invalid cooldowns retain rejection/fallback behavior.

## Reproducible local measurement

The originating repository is `Drowse-Lab/The-four-primitives-and-Weapons`, Minecraft 1.20.1 / Forge 47.4.0 / Java 17. Baseline: `7ab0db26e7ef26c76391e1dc513134719b8fc93b`. Its focused benchmark can be run from the modified checkout with:

```bash
bash sh/test/benchmark-luna-lisp.sh 7ab0db26
bash sh/test/test-luna-lisp.sh
bash sh/test/test-performance.sh
```

The benchmark compiles both versions into temporary directories, uses the same default formula and immutable seven-entry sensor map, warms up 250,000 six-rule batches per process, then measures three samples of 200,000 batches. It checks the aggregate result and reads per-thread allocated bytes using the JDK's `com.sun.management.ThreadMXBean`. It requires allocation measurement support. The script is in the mod repository, not bundled with this skill.

On macOS aarch64 with Homebrew OpenJDK 17.0.21.1, an initial run measured **10,104 → 1,032 allocated bytes per six-rule batch**, about **89.8% less allocation**. This includes remaining interpreter allocations; it is not zero-allocation evaluation. Repeat the benchmark on the target runtime rather than copying these values into a new report.

Do not translate this local result into a claimed percentage improvement in game FPS, server TPS, heap size, or total mod memory. A companion may evaluate different rules at different frequencies, and entity searches, rendering, and other mods may dominate the real workload. Dedicated-server gameplay, multiplayer, resource reload in-game, and companion-mod compatibility require separate runtime checks.
