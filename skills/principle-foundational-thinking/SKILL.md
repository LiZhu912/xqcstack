---
name: principle-foundational-thinking
description: "Before writing logic: choose the core types and data structures, sequence scaffold before features, ask what concurrent actors share."
disable-model-invocation: true
---

# FOUNDATIONAL THINKING

you cannot build an island on sand. (we tried. we scrapped the island.)

Get the data shape right before writing logic. Define core types early, trace every access pattern, and pick structures that match the dominant paths. DRY the structure, not every line.

Before sharing state between workers, ask what happens if another one changes it at the same time. if the answer isn't "nothing", isolate it.

Scaffold first: whatever helps every later phase (CI, tests, shared types) goes in first, after removing dead code. Small single-purpose commits.
