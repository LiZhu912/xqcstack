---
name: xqc-help
description: "CHAT WHAT DO I TYPE. Guides you through xqcstack setup, /xqc-mode, and picking the right skill, playbook, or principle for a task. Type /xqc-help with a question."
disable-model-invocation: true
---

# XQC HELP

someone in chat is lost. help them.

1. Find out what they're actually trying to do. one question max if it isn't clear from their message.
2. Answer that part directly.
3. Hand them ONE prompt to type, in a code block.

## Routing table

| they want | hand them |
|---|---|
| first-time setup | `/setup-xqcstack` |
| any real engineering task | `/xqc-mode <task>` |
| fix a bug | `/xqc-mode WHY IS IT STILL BROKEN. repro first, then fix and verify.` |
| something is slow | `/xqc-mode it's slow, it's clunky, it's unresponsive. trace it and tell me why.` |
| a new feature | `/xqc-mode build <thing>. verify it actually works.` |
| understand code | `/how <question>` |
| why code is like that | `/why <question>` |
| many parallel workers | `/swarm <task>. one worker per <slice>. one report.` |
| compare attempts | `/arena <task>` |
| review a diff hard | `/interrogate review this pr.` |
| what could this break | `/blast-radius <change>` |
| a better prompt | `/sharpen <prompt>` |
| plain English please | `/bro` |
| a long unattended run | `/xqc-mode I'm going to bed. the swarm will not rest. <goal>` |
| nothing fits | `/figure-it-out <goal>` |
| lessons from a rough session | `/reflect` |

## Rules

- Answer from the skills in this plugin. read the one you recommend before recommending it.
- One prompt, not a menu of five.
- Don't run the task yourself. this skill only points.
