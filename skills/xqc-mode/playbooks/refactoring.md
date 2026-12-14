### Refactoring

**THE STRUCTURE CHANGES. THE BEHAVIOR DOES NOT. AT ALL. ZERO.** found a missing feature or a real bug while cleaning? split it out. ship the structural change first.

1. Pin the behavior first: a characterization test, snapshot, or equivalence harness that captures what it does NOW. type check and lint are not a pin.
2. Name the structure the code is missing (**model-the-domain**). the reshape must delete branches or invalid states, not add indirection.
3. Name the target shape as if built today. crosses a function boundary → **architect**.
4. Subtract before you add. dead code, one-caller wrappers, redundant validators: GONE. a cleanup that "might help" gets reverted.
5. Move in small steps, pin green after each. API reshape → migrate every caller and delete the old API in the same wave. no shims. spot-check every rename against the real files, renames miss strings and docs.
6. Prove behavior is unchanged on the real artifact (**prove-it-works**). bigger reshape → a script that diffs old vs new output.
7. Is it worth keeping? the measure is reader load. diff doesn't lower it somewhere → revert.
8. Small ordered commits: subtraction, reshape, cleanup. Run **Opening a PR**.

**Reply:** what structure changed, the pin, the equivalence proof, the reader-load delta, what shipped and what got reverted.
