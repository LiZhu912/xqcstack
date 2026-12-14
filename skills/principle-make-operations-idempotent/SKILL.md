---
name: principle-make-operations-idempotent
description: "Converge to the same end state regardless of partial prior runs."
disable-model-invocation: true
---

# MAKE OPERATIONS IDEMPOTENT

the PC WILL crash mid-run. design for it.

Every state-changing operation converges to the right state however many times it runs and wherever the last run died. derive each step from the state that exists, not from what the last run meant to do: read current state, compare to the goal, apply only the difference.

Anything a run leaves behind (lock, temp file, half-written record, claimed job) must be recognizable as stale by the next run. write to a temp path and rename into place.

Test: what happens if this runs twice? what if the last run crashed at every possible point?
