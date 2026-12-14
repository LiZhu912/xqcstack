---
name: setup-xqcstack
description: "PROMOTE. DEMOTE. FIRE. Pick which models xqcstack uses per role and write the roster to a rule file. Use for /setup-xqcstack, 'fire that model', 'promote X', or changing xqcstack's model choices."
disable-model-invocation: true
---

# SETUP XQCSTACK (the HR department)

every model is an employee. some get promoted. some get demoted. some get FIRED live on stream. this skill writes the roster.

Write `~/.claude/rules/xqcstack-models.md`, a rule that sets xqcstack's model per role.

## 1. Detect who's on payroll

List the model ids you can actually pass to a subagent in this session. that's the source of truth. can't detect any → ask me to paste the ones I have. never invent a model id.

## 2. Load the current roster

If `~/.claude/rules/xqcstack-models.md` exists, read it: its `# budget` line, its role lines, and its `# fired` line are the current choices. otherwise start from the defaults in step 5.

## 3. The performance review

**(a) Budget.** ask me once which budget, with these exact labels, and name the current one if there is one:

- `whale: high reasoning, I CANT STOP`
- `normal: medium reasoning`
- `brokie: low reasoning, cheapest models`

**(b) Map it.** every role starts from its default and takes the budget's reasoning level. roles I changed by name keep my choice.

**(c) Show the roster and confirm.** every role with its model. ask whether to keep it or make changes. I can say "promote X to <role>", "demote X", or "fire X". a FIRED model goes on the `# fired` line and is removed from every role, and a fired model is never spawned by any skill. if firing empties a role, fill it with the next detected model of a different vendor and say so.

## 4. Validate

Every model written must be in the detected set and not fired. not available → stop and ask again.

## 5. Write the rule

Overwrite the whole file, so reruns are idempotent. shape:

```
---
description: xqcstack per-role model roster (overrides skill defaults)
---
# xqcstack roster. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` as a value: the role runs on the parent chat model.
# budget: normal (medium)
# fired:
feature, refactoring: <strongest code model>
bug-fix: <strongest code model>
perf-issue: <strongest code model>
judgment and prose: <strongest code model>
arena runners: <one model per vendor you have>
arena cross-judge pool: <models from vendors other than the parent's>
swarm workers: <cheap fast model>
interrogate reviewers: <one model per vendor you have>
```

## 6. Confirm

Say the roster was written and applies to new sessions. include one line naming who got promoted, demoted, or fired this round. e.g. "fired: <model>. you had a good run."
