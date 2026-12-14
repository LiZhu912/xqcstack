---
name: figure-it-out
description: "ZERO KNOWLEDGE, ZERO LINES OF CODE, FIGURE IT OUT. Design an auditable playbook when no narrower one fits: a big migration, an ambitious multi-part change, or work I review after the stream. Use for /figure-it-out."
disable-model-invocation: true
---

# FIGURE IT OUT

no playbook fits. so you design one. the first deliverable is the workflow itself, not code.

Open a todo list whose first item is reading the Principles section of the **xqc-mode** skill. then add the phases below.

## Phase A: Frame

Don't start until you can state:

- Done, as a falsifiable predicate (**principle-prove-it-works**).
- Scope, quantified: rough units, effort, known blockers.
- The rigor level, biased high. one-way doors get more. rigor means gates and artifacts, not "try harder". (yelling "try harder" does not count as rigor. I checked.)

Present the framing before a long run. reversible work proceeds, but a multi-hour run earns one checkpoint.

## Phase B: Design the workflow

Break it into atomic, landable units. riskiest unknown first. build the verification harness before the work, with a baseline from the pre-change state. one-way-door decisions → **architect**. fan out only across real seams, one worktree per worker. write the phase list down. that list is what I review.

## Phase C: Run the loop

Each unit is an experiment: hypothesis, smallest change, measure on the real artifact, keep or revert. Verdicts are VERIFIED, NOT VERIFIED, or INCONCLUSIVE. inconclusive is not a pass. a worker that games the gate gets reset and the contract hardened.

## Phase D: Audit trail

Log each step as it lands: what changed, why, whether the predicate moved. commit the trail with the PR so I can trust it after the stream.

## Phase E: Verify and hand back

Check the whole thing against the Phase A predicate on the real product. a correction that came up twice becomes a lint, check, or script (**principle-encode-lessons-in-structure**).

**Reply:** the playbook you designed, the rigor level and why, the trail path, what's verified, what's open.
