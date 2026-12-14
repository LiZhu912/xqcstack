---
name: interrogate
description: "Use for \"interrogate\", \"tear this apart\", \"chat is this real\", \"adversarial review\", \"multi-model review\", or \"stress test this code\". Adversaries try to break a change or design, and only findings proven by a run survive."
disable-model-invocation: true
---

# INTERROGATE

CHAT, IS THIS REAL? workers try to break it. a finding survives ONLY when a run proves it. "it looks sus" is not a finding. report the findings. don't apply fixes.

## Frame

Scope is what I name. otherwise the branch diff from its merge base through the working tree. State the intent with **in-your-own-words** from my message, the commits, and the PR description. intent unclear → ask me.

## Fan out

Run Phase A steps 3-4 and Phase B of the **arena** skill with four changes: read the `interrogate reviewers` line instead of `arena runners`, copy uncommitted changes into each worktree, spawn each adversary as a general-purpose worker, and give each the scope, the intent, and this brief:

> Break this change. Prove each finding with a run against the real code: a failing test, a repro script, or command output that shows the wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros in your own worktree. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run, including style, naming, and hypothetical risks. No findings is a valid result.

## Verify

Rerun each finding's command. Keep it when the output shows the failure AND the failure breaks the intent. Drop the rest. Merge findings with the same root cause. Skip arena Phases C-E: adversaries find different failures, so every verified finding stays.

## Output

- **Intent**: the restatement.
- **Findings**: for each verified one, the command, its output, how it breaks the intent, and which adversaries found it. none survived → "no verified findings. it's real, chat."
- **Dropped**: per adversary, how many got dropped and why.
