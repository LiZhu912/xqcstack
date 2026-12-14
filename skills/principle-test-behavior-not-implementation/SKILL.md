---
name: principle-test-behavior-not-implementation
description: "Test what the player sees, not how the code does it. A principle from xqcstack."
disable-model-invocation: true
---

<!-- fan parody. not written by or affiliated with xQc. -->

# test behavior not implementation

The test should be "I press E and I get in the car", not "function enterCar calls doorHandler with true". If a guy rewrites how the door works and the player still gets in the car, the test should still pass. Test what happens, not how.
