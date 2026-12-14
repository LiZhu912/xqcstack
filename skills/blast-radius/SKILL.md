---
name: blast-radius
description: "WHAT ELSE DID THIS BREAK. Find what a change could break beyond the diff, and prove the one fact it's safe because of by running real code. Use for 'blast radius of X', 'what could this break', or a small diff you don't trust."
disable-model-invocation: true
---

# BLAST RADIUS

asked for a small change, got random explosions in the playtest. never again. find what this change breaks SOMEWHERE ELSE, before it ships.

Listing callers is not the job. grep does that in a second. the job is the breakage grep won't show.

## Don't trust your own writeup

A writeup that sounds right is worthless. find the one or two facts the change's safety rests on and prove them by running code. For each fact, get it as far down this list as is cheap and say where it stopped:

1. You said so. worthless.
2. You pointed at the line (`file:line`, or the library's own source).
3. You walked the failure step by step and it can't reach.
4. You ran it: a script or test calling the real code that fails loud if you're wrong.
5. You reproduced it in the running app.

## Steps

1. Read the change: the diff, the symbols it adds, changes, and deletes, and what it now does differently, including what the diff doesn't spell out.
2. Find the one fact it's safe because of. if it holds, most risky cases clear at once. spend your time here.
3. Look where grep stops: library source at its pinned version, timing (microtasks, teardown), wire formats, DB columns, other languages reading the same bytes.
4. Be honest about each risk: real likelihood, real cost. confirmed risks in one list, checked-and-cleared in another. real `file:line` only. never invent a caller.
5. Prove the one fact with a script that runs the real code. paste what happened.
6. Big or wide change → run it as an **arena**. different models catch different bugs.

## Hand back

- **What it does**, including the non-obvious part.
- **The one fact it's safe because of**, the step you got it to, and the proof. couldn't prove it → "unproven".
- **Risks**: how it breaks, `file:line`, how likely, how bad, how to check.
- **Cleared**: what you checked and why it's fine.
- **Before you merge**: the cheapest test or repro that catches the real bug.
