---
name: principle-separate-before-serializing-shared-state
description: "20 workers, one file. what did you THINK would happen."
disable-model-invocation: true
---

# SEPARATE BEFORE SERIALIZING SHARED STATE

give every worker its own file. they will still all edit `main.lua`. nobody knows why. it's a law of nature.
