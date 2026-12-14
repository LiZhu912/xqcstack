---
name: principle-explain-the-number
description: "Apply before you trust, report, or act on a number you measured. Find what limits it, and rule out that it measured something else."
disable-model-invocation: true
---

# EXPLAIN THE NUMBER

"$70 in one minute" is a number. explain it before you post it.

- **Write the decision before you run.** name the result that would change it and the noise floor. stop when run-to-run spread is bigger than the effect.
- **Ask "why not double?"** name the resource or path that bounds the result, from a profile or counters taken during the run. a guess from reading code is not a limiter.
- **List what else it could be measuring**: errors, skipped or cached work, code that never ran, noise. rule each out with evidence.
- **Keep the run count, the spread, and the limiter with the number.**
