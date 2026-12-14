---
name: principle-separate-before-serializing-shared-state
description: "Eliminate the sharing first; serialize structurally only when one shared writer is a real invariant."
disable-model-invocation: true
---

# SEPARATE BEFORE SERIALIZING SHARED STATE

20 workers, one file. what did you THINK would happen.

When concurrent workers might write the same file, branch, key, or object, first ask whether they need one shared thing or are publishing independent facts. default: each worker gets its own file, key, branch, or directory, merged where it's read.

Only when one shared target is a real invariant, serialize structurally: a lockfile, a single writer, sequential phases, compare-and-swap. "please don't both write it" in a prompt is not concurrency control.
