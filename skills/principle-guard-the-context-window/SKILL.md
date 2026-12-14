---
name: principle-guard-the-context-window
description: "Route bulk to subagents; keep summaries in the main thread, not raw payloads."
disable-model-invocation: true
---

# GUARD THE CONTEXT WINDOW

the main chat is the stream. don't flood it.

A full context window makes reasoning worse and stalls progress.

- Size phases and cap scope: limit files per phase, set turn budgets.
- Route bulk reads, long logs, and fan-out to workers. they bring back summaries, not dumps.
- Point at files instead of pasting them.
- Don't re-read what you already have.
