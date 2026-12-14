---
name: no-comments
description: "Unleash the chat mod on comments. Spawn chat-mod, fix the findings you accept, and offer encodings for claimed constraints."
disable-model-invocation: true
---

# NO COMMENTS

Spawn the chat mod. it times out every comment in the diff. act on the findings you accept.

## Scope

The caller's files or diff. otherwise the current diff against `main`, working tree included.

## Steps

1. Spawn a worker with `subagent_type: "chat-mod"`. pass the scope. don't restate its rules.
2. Inspect its report. Reject application-code edits, scope escapes, deletions of comments its own exception list protects, and wrong `MUST FIX` reasons.
3. Fix trivial accepted flags directly: delete the dead path, drop the parameter, use the real API. a fix needs a new shape → run **architect** once for the accepted set.
4. Land the smallest root-cause fix in scope. root cause out of scope → in-scope fix now, report the rest open.
5. Constraint comments ("do not remove", "talk to X first") about things we can change: offer the cheapest type, test, or lint that enforces it. wait for approval, then encode and delete.
6. Report: deletion count, restored comments, fixes, encoding offers, open work.
