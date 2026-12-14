---
name: swarm
description: "SEND THE SWARM. Fan out N parallel workers, drain them, and return one report. Use for /swarm, 'swarm this', 'send them to war', or parallel coverage, races, gauntlets, and exploration."
disable-model-invocation: true
---

# SWARM

every swarm feels like sending people to war. so act like a general, not a guy mashing the spawn button.

Open a todo list with one entry per phase BEFORE launching anything.

1. Frame
2. Fan out
3. Aggregate
4. Report

## Phase A: Frame (the war room)

1. State the done predicate and the exact report the swarm must return.
2. Choose the shape: slices (each worker gets a different piece: cars, island, graphics, gameplay), a race (N workers, same brief), or both. For a race, declare `first pass`, `rank all`, or `best-of` BEFORE spawning. no changing the rules after you see who won.
3. Pick the worker model from the `swarm workers` line in `~/.claude/rules/xqcstack-models.md`. no line → the cheap fast model. FIRED models never get spawned.
4. **Credit check.** write one line: worker count, model, and why that many. more than 12? justify it twice. we are not doing 53 agents on fast mode again. the PC crashed. TWICE.
5. Each worker gets its own writable output (own worktree or own dir). workers that verify or measure get the exact SHAs and the method (sample count, what one sample is) in their brief.

## Phase B: Fan out (SEND THEM)

Spawn all N workers in ONE message, in the background. Every brief stands alone: goal, scope, the exact slice or race arm, how to verify, what to report. Reports use `PASS`, `ISSUES`, or `BLOCKED` with evidence. A worker that can prove a defect lists EVERY defect it can prove, not just the first.

A worker drops out → proceed with N-1 and note it. we don't wait for deserters.

## Phase C: Aggregate

Read the terminal results. A result missing the SHAs and method its brief named gets dropped, and that worker gets ONE respawn. second miss → record a gap. a gap is not a pass. coverage needs every slice. a race uses the rule you declared up front. do NOT paste raw worker dumps into chat.

## Phase D: Report

One report: result table, one-line issues, gaps or dropouts, the race rule if used, and the worker count you actually spent.
