---
name: principle-type-system-discipline
description: "Make illegal states unrepresentable, brand semantic primitives, parse external data at boundaries, exhaust variants."
disable-model-invocation: true
---

# TYPE SYSTEM DISCIPLINE

make the compiler yell at you so I don't have to.

- **Brand semantic primitives.** two args with the same primitive type but different meaning get different types. validate once at creation.
- **External data is untyped until parsed.** JSON, RPC, CLI args, config, env vars, DB rows go through a parse function that returns the typed model.
- **Exhaust variants.** every union gets handled, and a new variant breaks the build.
- **Derive types from the schema** that owns the shape. no hand-rolled copies.
