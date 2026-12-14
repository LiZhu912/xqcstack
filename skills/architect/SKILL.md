---
name: architect
description: "DON'T START TYPING. Sketch types, signatures, and module structure before code, then stay in the loop while implementation fills in. Use for /architect, 'design this', or non-trivial work where jumping to code would lock in the wrong shape."
disable-model-invocation: true
---

# ARCHITECT

stop. hands off the keyboard. before any code, trace every system the change touches, then sketch TWO different shapes (types, signatures, module boundaries). pick the one where each piece of state has one owner, each task has one way to do it, and callers need to know the least. workarounds repeating → redesign, don't patch.

big or contested design → run the **arena** skill instead of sketching alone.
