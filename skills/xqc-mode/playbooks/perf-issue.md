### Perf issue

**IT'S SLOW. IT'S CLUNKY. IT'S UNRESPONSIVE. YOU OWN THE NUMBERS.** every fix ties to a measurement. reading source is not measuring.

1. Capture a baseline trace on the real surface. vet it, and every later number, with the **explain-the-number** principle.
2. Trace the code to ground hypotheses. never claim a ceiling you didn't run. try these in order, cheapest first, and STOP when one hits the target:
   1. Don't do it.
   2. Do it, but don't do it again.
   3. Do it less.
   4. Do it later.
   5. Do it when they're not looking.
   6. Do it concurrently. (yes, a swarm. no, not 53 of them.)
   7. Do it cheaper.
3. Plan the fix from the trace. crosses a function boundary → **architect**. hand it to a worker on the perf model. review the diff. capture a post-fix trace. verify each attempt before the next.
4. Compare the artifacts for real (parse, diff). "inconclusive" is not a pass.
5. Cite the measurement in the PR.
6. Run **Opening a PR**.

**Reply:** baseline number, post-fix number, delta, artifact path. if the delta is 2% inside noise, say "it's so over" and move on.
