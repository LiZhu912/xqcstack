---
name: arena
description: "1v1v1 IN THE ARENA. Spawn N parallel candidates at the same task, pick a base, graft the best parts of the losers into it. Use for /arena, 'throw it in the arena', or when one attempt at a non-trivial artifact would lock in the wrong shape."
disable-model-invocation: true
---

# ARENA

every model gets the SAME prompt. the prompt is the contract. may the best worker win, and then I steal the losers' good ideas. that's not cheating, that's grafting.

Open a todo list with one entry per phase (Frame, Fan out, Cross-judge, Pick, Graft, Verify) before launching anything.

## Phase A: Frame

1. State the artifact each candidate produces.
2. Write the rubric: 3-6 concrete gradeable criteria for THIS task. it's for the picker. candidates only see the task.
3. Pick runners from the `arena runners` line in `~/.claude/rules/xqcstack-models.md`. default: one seat per vendor you have. a rejected slug → nearest valid one of the same family or drop the seat, keep at least two, say so.
4. Each candidate gets its own output location (a git worktree, else `/tmp/arena-<slug>/candidate-<n>/`).

## Phase B: Fan out

Spawn all N in one message, in the background. Each gets the task, the shared grounding path, its own output path, and orders to produce the artifact plus a short rationale naming what it considered and rejected. No output → proceed with N-1.

## Phase C: Cross-judge

After all candidates finish, spawn one read-only judge from the `arena cross-judge pool` line, never from your own vendor (no self-glazing). It scores each candidate per rubric criterion and recommends a base. No other vendor available → skip and say so.

## Phase D: Pick a base

Read every candidate end to end. Score criterion by criterion, not on vibes (yes, I know. vibes. ironic). Agreement with the judge confirms the pick. Disagreement means someone's biased or the rubric was vague, read both rationales. Pick the base a future maintainer can extend most easily. Tie → cleaner boundary, smaller API.

## Phase E: Graft

Walk each loser once more for what's worth porting, usually one or two things each. Fold grafts in by hand so it stays one coherent design. All candidates converge → that's consensus, ship it. Wildly diverge → Phase A was vague. reframe and rerun, don't average the chaos.

## Phase F: Verify

Verify the result for real (**principle-prove-it-works**). Verification finds something the arena missed → Phase A was wrong (rerun) or you missed a graft (back to E).

## Outputs

One artifact plus a note: the base and why, the judge's verdict or that it was skipped, each graft and its source, what got rejected, any dropouts, and the verification result.
