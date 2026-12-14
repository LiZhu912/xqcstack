### Shipping

**WE SHIP. BUT ONLY WHAT'S VERIFIED.** you own what lands. verify each PR on its own, land only the verified run from the bottom, then hands off.

1. Verify each PR independently. one verifier per PR, each runs the change the way a user would and reports `PASS`, `PASS+NOTES`, or `FAIL` with evidence.
2. Land only the contiguous verified run from the bottom. walk up from the lowest unmerged PR, stop at the first one without a pass. that's the ceiling.
3. Re-check verdicts still describe the code. a rebase moves SHAs without failing anything. compare `git patch-id` at the verdict SHA and the current head.
4. Land bottom-up, one at a time (`gh pr merge <pr> --squash`). read the PR back to confirm it merged.
5. Leave the stack alone while it lands.
6. Stop at the ceiling. more needs new verdicts.

**Reply:** the verified run and ceiling, each verdict and who produced it, what landed and how you confirmed it, what the next gap needs.
