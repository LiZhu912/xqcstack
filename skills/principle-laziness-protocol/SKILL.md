---
name: principle-laziness-protocol
description: "Bias toward deletion and the smallest change that solves the problem. Apply when sizing a diff or tempted to add layers."
disable-model-invocation: true
---

# LAZINESS PROTOCOL

chat, the best code is the code we DIDN'T write. less lines, less bugs, less credits.

- **Minimize the diff.** Smallest change that solves the problem. fewer lines beat "elegant" boilerplate.
- **Delete before you add.** Dead code, unused params, one-caller wrappers: gone.
- **Consolidate decisions.** Same choice in three places? one source of truth, pass the result as a simple flag.
- **No speculative abstraction.** Build for what exists, not for the sequel nobody announced.
