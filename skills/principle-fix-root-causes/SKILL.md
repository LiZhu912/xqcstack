---
name: principle-fix-root-causes
description: "Trace each symptom back to the first place the system went wrong and fix it there. A guard is a fix only when the state it handles is legitimate."
disable-model-invocation: true
---

# FIX ROOT CAUSES

the car isn't broken because of the car. find out WHY.

Fix the fault, not where it surfaced. the root cause is the first place the system did something it shouldn't, or failed to handle a state it should.

- Reproduce first. ask "why" until the answer is a wrong decision in the code. stuck → instrument and read the real state.
- Is the triggering state legitimate? yes → handle it where the code broke. no → a check there hides the bug. find what produced it. guards, retries, swallowed errors, and clamped values are not fixes for illegitimate state.
- Fix the pattern, not the instance. find every place with the same fault.
- Took a deep dig? propose the cheap always-on signal that would have shown it at first look.
