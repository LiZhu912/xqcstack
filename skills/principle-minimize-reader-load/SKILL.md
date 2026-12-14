---
name: principle-minimize-reader-load
description: "Count layers between question and answer, and hidden state in the reader's head; collapse one-caller wrappers and shrink mutable scope."
disable-model-invocation: true
---

# MINIMIZE READER LOAD

if chat can't follow the code in 30 seconds, chat leaves. same for the next engineer.

Reader load has two axes: layers between the question and the answer, and hidden or mutable state the reader has to hold. guard both.

- Collapse layers that only forward: one-caller wrappers, adapters with one implementation, pass-through methods. inline them.
- Shrink state scope: returns over mutations, locals over fields, fields over module state, module state over globals. derive instead of sync.
- Name an invariant once at the boundary, not in every consumer.

Test: can a new reader answer "where does X come from?" and "what can change X?" in under 30 seconds?
