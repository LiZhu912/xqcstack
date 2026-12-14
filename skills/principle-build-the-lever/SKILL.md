---
name: principle-build-the-lever
description: "Apply to any non-trivial work. Build the tool that does or proves it (codemod, script, generator, or a skill your workers follow) instead of working by hand."
disable-model-invocation: true
---

# BUILD THE LEVER

I wanted shortcuts for my long prompts. that's a lever. build the tool, don't do it by hand.

- Do the first unit by hand, then build the tool and prove it by rerunning it on that unit. make it safe to rerun.
- A deterministic tool beats fan-out. when you do fan out, write the recipe and the verification contract as one skill the workers read and can't edit.
- Applying this produces a file. no script, codemod, or generator in the diff means you didn't apply it.
- Smallest script that does the job. never a framework.
