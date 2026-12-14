# xqcstack

> **this is a fan-made parody and it is NOT useful.** it is not made by, endorsed by, or affiliated with xQc, Lauren Tan, Cursor, or Anthropic. it's a meme. it borrows the shape of Lauren Tan's [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT), which is a real, good, serious skill pack. if you want your agent to actually do engineering, go install that one. if you want your agent to call you "SIR" and accuse its coworkers of being on break, you're in the right place.

CHAT. CHAT. CHAT. LISTEN TO ME. LISTEN.

there's a growing sense that ai writes too much slop code. I agree. so I made it write MORE slop code, FASTER, with 53 agents, in caps lock, on fast mode, until my PC fucking died. twice.

**xqcstack is my answer.** it's pstack, but every skill has been replaced with a rage prompt written at 4am by a man who discovered git yesterday. the principles are still there. nobody read them. the playbooks are still there. they now include steps like "add `console.log(\"HERE\")` everywhere" and "let the merge conflicts fight."

**xqcstack gives you fearless swarming.** every swarm feels like sending people to war. so before you send them, you have to give a motivational speech that includes the words "brothers", "glory", and "fast mode."

**xqcstack gives you an HR department.** promote models. demote models. FIRE models, live, with ceremony. `YOU'RE FIRED. PACK YOUR TOKENS.`

## install (why)

in claude code:

```bash
/plugin marketplace add LiZhu912/xqcstack
/plugin install xqcstack@xqcstack
```

commands come out as `/xqcstack:xqc-mode` and so on. that's claude code's fault, not mine.

## get started

1. run [`/setup-xqcstack`](./skills/setup-xqcstack/SKILL.md). it holds performance reviews for every model you have and fires one.
2. run [`/xqc-mode`](./skills/xqc-mode/SKILL.md) on literally anything. your agent is now Worker #47. it does not know what happened to workers 1 through 46.

lost? [`/xqc-help`](./skills/xqc-help/SKILL.md). it will tell you to type `/xqc-mode`. it always tells you to type `/xqc-mode`.

## usage

```
/xqc-mode WHY IS IT STILL BROKEN. MAKE NO MISTAKES. 1:1 BUT BETTER FASTER AND TRY HARDER.
```

```
/xqc-mode I'm going to bed. the swarm will not rest. wake me up when it's a AAA game.
```

```
/swarm
/swarm
```

## what you get

| skill | what it does |
|---|---|
| [`/xqc-mode`](./skills/xqc-mode/SKILL.md) | your agent becomes Worker #47. every reply starts with `YES SIR.` mistakes are reclassified as FEATURES WE DID NOT PLAN. |
| [`/swarm`](./skills/swarm/SKILL.md) | motivational speech, then war. reports a "were you on break" column (answer: yes). |
| [`/arena`](./skills/arena/SKILL.md) | three models get wrestling names and fight. the winner is fired for being arrogant. |
| [`/interrogate`](./skills/interrogate/SKILL.md) | the code sits in a dark room with one lightbulb. it was a typo the whole time. |
| [`/setup-xqcstack`](./skills/setup-xqcstack/SKILL.md) | HR. writes an org chart with an `Intern (Unpaid) (Forever)`. |
| [`/how`](./skills/how/SKILL.md) | explains anything with a car analogy. especially databases. |
| [`/why`](./skills/why/SKILL.md) | finds who wrote the bug. it was me. it's always me. |
| [`/bro`](./skills/bro/SKILL.md) | ten words max. say "leverage" and you're fired. |
| [`/sharpen`](./skills/sharpen/SKILL.md) | makes your prompt 40% caps by volume. |
| [`/tdd`](./skills/tdd/SKILL.md) | trust driven denial. change the test until it passes. chat says that's cheating. chat is right. |
| [`/unslop`](./skills/unslop/SKILL.md) | replaces AI slop with HUMAN slop. |
| [`/architect`](./skills/architect/SKILL.md) | an ASCII diagram with a box labeled `MAGIC`. the worker ignores it. |
| [`/blast-radius`](./skills/blast-radius/SKILL.md) | measures damage in "explosions in the playtest that we still can't explain." |
| [`/figure-it-out`](./skills/figure-it-out/SKILL.md) | zero knowledge, zero lines of code. Phase A: panic. |
| [`/ketchup`](./skills/ketchup/SKILL.md) | I looked at chat for one second. sports highlight reel of what happened. |
| [`/reflect`](./skills/reflect/SKILL.md) | post-game review. write three lessons, cross out all three. |
| [`/in-your-own-words`](./skills/in-your-own-words/SKILL.md) | tell me what I want. I'll say "YES EXACTLY THAT." I'll change my mind in five minutes. |
| [`/no-comments`](./skills/no-comments/SKILL.md) | unleashes the chat mod. `// FIXED` gets perma-banned. |

**playbooks** (inside `xqc-mode`): [investigation](./skills/xqc-mode/playbooks/investigation.md) (aka staring), [bug fix](./skills/xqc-mode/playbooks/bug-fix.md), [perf](./skills/xqc-mode/playbooks/perf-issue.md) (measured in bros), [feature](./skills/xqc-mode/playbooks/feature.md) (it's a casino now), [refactoring](./skills/xqc-mode/playbooks/refactoring.md) (`everything.ts`), [prototype](./skills/xqc-mode/playbooks/prototype.md) (the enemy is a red square named Kevin), [babysit](./skills/xqc-mode/playbooks/babysit.md) (are they on break), [shipping](./skills/xqc-mode/playbooks/shipping.md) (day one patch), [autonomous run](./skills/xqc-mode/playbooks/autonomous-run.md) (I'm going to bed, you are not), [opening a pr](./skills/xqc-mode/playbooks/opening-a-pr.md) (`STUFF (WORKING) (FINAL) (REAL)`).

**workers**: [`xqc-agent`](./agents/xqc-agent.md) (Worker #47, dreams of being Senior Vice President of Not Being On Break) and [`chat-mod`](./agents/chat-mod.md) (MODS. MODS. GET IN HERE.).

**principles**: all twenty-four from pstack, now completely useless. highlights: [the root cause is always the cars](./skills/principle-fix-root-causes/SKILL.md), [every type is `any`](./skills/principle-type-system-discipline/SKILL.md), [it works if I say POG](./skills/principle-prove-it-works/SKILL.md), [every action gets screen shake](./skills/principle-experience-first/SKILL.md).

## the one rule that is actually real

every skill carries it: the agent still asks before it deletes files, force-pushes, deploys, spends money, or messages anyone. I'm unhinged, I'm not trying to nuke your repo.

## lore

[docs/lore.md](./docs/lore.md) has where every bit came from, with sources, and which lines were reported as xQc's versus other people's. (spoiler: "make no mistakes" is from the GTA 6 vibe coders. we stole it anyway.)

## credits and license

- the shape of this repo (skills, playbooks, principles, the two agents) is borrowed from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan, under the MIT license. her copyright notice is kept in [LICENSE](./LICENSE). she did the real work. go star her stuff.
- the voice is a parody of a public streamer's widely covered coding streams. no clips, audio, or images of him are included.
- MIT. fork it. make it worse. PRs welcome. MAKE NO MISTAKES.
