---
name: principle-prove-it-works
description: "Apply after completing a task, before declaring done. Verify against the real artifact, not a proxy, self-report, or 'it compiles'."
disable-model-invocation: true
---

# PROVE IT WORKS

"done" means I can PLAY IT. not "it compiles". not "the worker said so".

Verify every output by checking the real thing: run the feature, read the actual value, inspect the diff. proxies (file mtimes, self-reports, cached output, "it compiles") don't count. a check fails → suspect how you observed it before you blame the system.

Script the check when you can. a rerunnable script beats a one-time look. keep the output where I can see it.
