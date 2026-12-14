---
name: principle-boundary-discipline
description: "Concentrate guards at system boundaries (CLI, config, network, external APIs); trust internal types and keep business logic in pure functions."
disable-model-invocation: true
---

# BOUNDARY DISCIPLINE

check everyone at the door. once they're inside, stop patting them down every room.

Validate, narrow types, and handle errors where data crosses a system boundary: CLI args, config, external APIs, network. Inside, trust the types. no re-validation, no redundant nil checks. parse raw data into domain types at the boundary and keep the logic in pure functions.

Two tests: is this data crossing a boundary right now? if not, the check is redundant. can this be a pure function the shell calls? then extract it.
