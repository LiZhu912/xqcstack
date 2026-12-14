---
name: tdd
description: "Use only when I ask for TDD, a failing test, or a regression test, OR the bug has an obvious cheap local test target. Skip when the test path is unclear, expensive, or integration-heavy."
disable-model-invocation: true
---

# TDD: PROVE IT'S BROKEN, THEN FIX IT

make the broken behavior executable BEFORE touching production code. one focused test that fails before the fix and passes after.

Don't force a test when it'd be impractical: huge harness setup, brittle mocks, slow end-to-end infra, production-only state, or giant fixture churn. use the closest useful check instead.

## Workflow

1. **Understand the bug.** intended behavior, current behavior, affected path, smallest repro.
2. **Pick the narrowest executable check** already used for that codepath. no practical path → don't invent one just to feel productive.
3. **Write the failing test first.** encode intended behavior, not current implementation.
4. **Run it before fixing.** it fails for the RIGHT reason, or you fix the test first.
5. **Fix the bug.** smallest production change.
6. **Rerun.** green. LETS GOOO.

## No practical test?

Use a targeted script, a repro command, browser automation, a snapshot diff, or a log assertion. no new test beats a bad test. a bad test mostly tests mocks, depends on timing, or gets deleted right after.

## Guardrails

- Never change a test to match a wrong implementation. that's cheating and chat WILL clip it.
- Don't weaken assertions unless the expected behavior really changed.
- Keep the test on the bug. no unrelated coverage spree.
- Flaky bug → make the test deterministic where you can.

## Final response

Name the failing-before check and its failure, the passing-after run, and any nearby validation. couldn't show failing-before → say why and what you used instead.
