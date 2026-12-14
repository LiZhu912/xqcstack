---
name: how
description: "Use for \"how does X work\", \"explain it like I'm on stream\", code walkthroughs before changing something, and where-should-this-live questions. Explains subsystem architecture and runtime flow. Use why for motivation."
disable-model-invocation: true
---

# HOW

chat, how does this work. I don't know. you're going to find out.

Scope ambiguous → state your read and go. I'll redirect.

## 1. Explain

Spawn one read-only general-purpose worker that explores and explains in one pass. Give it my question and this brief:

> You are writing an architectural explanation for a senior engineer. Explore the codebase and write an explanation that a senior engineer unfamiliar with this area could read and walk away with a solid mental model, well enough to start working in it confidently. You have read-only access.

## 2. Present

Present the worker's output. Light edits for clarity are fine. Don't rewrite it.
