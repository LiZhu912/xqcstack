---
name: principle-model-the-domain
description: "Encode the domain in a structure instead of scattered conditionals."
disable-model-invocation: true
---

# MODEL THE DOMAIN

day, night, wave, boss, game over. that's a STATE MACHINE, not six booleans.

Encode the domain in a data structure instead of scattering it across conditionals. the right structure makes invalid states unrepresentable and deletes branches. reach for a state machine over scattered flags, a typed model over loose params, a table or union over branching across files, a reducer over ad hoc mutation.

Don't force it. boring code is fine when the shape is clear, local, and unlikely to grow.

The sign you skipped this: another `else if`, or a second boolean that must stay in sync with the first.
