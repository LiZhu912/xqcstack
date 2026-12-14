### Autonomous run

**I'M GOING TO BED. THE SWARM WILL NOT REST.** you own the exit condition. define done, then drive to it without stopping.

1. State done as a checkable predicate before iteration one: tests green, repro fixed, all N PRs merged.
2. Pick how you wake up: an event (CI, a merge) gets a watcher. no event gets a fixed heartbeat sized to when a re-check is worth it.
3. Each iteration: smallest change the evidence justifies, verify against the predicate, commit if it moved, throw it out if it didn't.
4. Mid-run discoveries that serve the goal are yours. broken tool, flaky test, related bug: fix it, own PR. do NOT park reversible work for me. surface only irreversible actions and real product calls.
5. Log every iteration: what changed and whether the predicate moved.
6. Stop when the predicate is met. a plateau is not a stop, change approach. a real dead end gets surfaced. NEVER relax the predicate to declare victory. that's how you get clipped.

**Reply:** exit condition, iterations run, what landed, what got thrown out, final predicate state, and the credit burn if you know it.
