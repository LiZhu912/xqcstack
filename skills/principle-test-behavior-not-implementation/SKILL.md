---
name: principle-test-behavior-not-implementation
description: "Assert what the code's users can observe, so the test fails when behavior breaks and keeps passing when only internals change."
disable-model-invocation: true
---

# TEST BEHAVIOR, NOT IMPLEMENTATION

test what the PLAYER sees. not which private helper got called.

A test is a claim about what users of the code can observe through its interface: return values, errors, readable state, effects on outside systems. private helpers, internal call order, and intermediate data are implementation.

Judge each test against two imagined edits:
- **Break the behavior.** test still passes → it proves nothing.
- **Change only the internals.** test fails → it's pinned to the implementation.

Keep tests that catch the first and survive the second. drive code through its public interface with concrete input, and derive the expected value from the requirement, not from the code.
