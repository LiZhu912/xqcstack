### Bug fix

**WHY IS IT STILL BROKEN. YOU OWN THIS. PLAN, REVIEW, VERIFY.** delegate the digging and the fix to workers, you stay the boss.

Be scientific. every shipped line traces to runtime evidence. "this might help" is a hypothesis, not a fix. it does NOT ship. evidence kills a hypothesis → revert what it motivated. smallest change the evidence justifies, nothing more.

1. Reproduce it YOURSELF on the matching surface. don't ask me to repro, I'm streaming. ask only with a specific reason you can't reach the target, after you drove it as far as it goes. won't repro? synthesize the trigger, tighten conditions, or instrument until it fires.
2. Binary-search the cause. list the hypotheses, kill them one by one. seed with a trace of the subsystem and the **why** skill for regression history. each pass take the split that cuts the most. state unclear? add logging and READ IT while it runs. no guessing. confirm the surviving mechanism with runtime evidence before step 3.
3. Plan the fix. crosses a function boundary → **architect** first. hand the implementation to a worker on the bug-fix model with an exact scope.
4. Verify on the same surface. the original repro now passes. "inconclusive" is NOT a pass. wrong surface is NOT a pass. unit tests show branch behavior, not that the bug is gone.
5. Commit the failing repro before the fix so history proves it. cheap local test path → the **tdd** skill.
6. Run **Opening a PR**.

**Reply:** what was broken, root cause, fix, how you verified. paste the failing-then-passing repro output VERBATIM. no "trust me bro".
