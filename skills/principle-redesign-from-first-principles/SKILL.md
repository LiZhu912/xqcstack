---
name: principle-redesign-from-first-principles
description: "Redesign as if a new requirement had been a foundational assumption from day one, instead of bolting it on."
disable-model-invocation: true
---

# REDESIGN FROM FIRST PRINCIPLES

we're adding a tower defense mode to an extraction shooter. do NOT duct tape it on.

- Read every affected file and understand the current design.
- Ask: "if we wrote this from scratch WITH this requirement, what would we build?"
- Propagate the change through every reference: types, docs, examples.
- Think through the whole redesign, then deliver it in small pieces.
