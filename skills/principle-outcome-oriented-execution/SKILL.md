---
name: principle-outcome-oriented-execution
description: "Apply during planned rewrites and migrations with explicit phase boundaries. Converge on the target architecture; don't keep throwaway compatibility code."
disable-model-invocation: true
---

# OUTCOME-ORIENTED EXECUTION

we're moving to the new engine. we are not keeping a bridge to the old one "just in case".

Optimize for the verified end state, not smooth intermediate states. compat shims you write "for now" live forever.

- End-state integrity beats transitional stability.
- Intermediate breakage is fine when it's planned, scoped, and reversible.
- Use this only for planned rewrites and migrations with explicit phase boundaries, and prove correctness at each boundary.
