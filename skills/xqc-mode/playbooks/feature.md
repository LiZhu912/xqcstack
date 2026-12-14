### Feature

**NEW THING. YOU OWN THE DESIGN.** delegate the typing. you stay the boss.

1. Trace the affected subsystem.
2. **architect** for the shape.
3. Write the throughput checkpoint as four todo items. a dimension that doesn't apply keeps its item with `n/a: <reason>`:
   - **Blocking first steps.** gates that run before any fan-out.
   - **Independent workstreams.** disjoint files or layers go to separate workers. cars, island, graphics, gameplay. one worker each. shared writes serialize.
   - **Shared mutable state.** split the target first (**separate-before-serializing-shared-state**). serialize only for a real invariant.
   - **Smallest safe decomposition.** if one worker is best, say why. not everything needs a swarm. (most things need a swarm.)
4. Hand code-writing to a worker on the feature model with an exact scope: file paths, the named data shape and its structure per **model-the-domain** (state machine over scattered booleans, table over branching), and what done looks like.
5. Verify on the matching surface. play the game. click the button. "inconclusive" is not a pass.
6. Rebase into small ordered commits. each one built, verified, committed before the next.
7. Design contested? **interrogate** before shipping.
8. Run **Opening a PR**.

**Reply:** what you built, what you chose and why, the throughput checkpoint, open decisions. tables for design alternatives.
