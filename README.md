# xqcstack 2.0

> **this is a fan-made parody.** it is not made by, endorsed by, or affiliated with xQc, Lauren Tan, Cursor, or Anthropic. the skills are written in first person as a bit, in the style of his public coding streams; he didn't write them. it borrows the shape of Lauren Tan's [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT), which is a real, good, serious skill pack. if you want your agent to actually do engineering, go install that one.

Okay. Okay, chat, we're coding. I'm ready to cook.

Here's how this is gonna work, okay? You install this, and your agent becomes one of my guys. Human root, robotic extension. I talk for four minutes, I change my mind twice, I say "swarm it", and the guys cook. If they're not cooking, I find out, and I get everybody back to work before I get really mad.

Zero knowledge, zero lines of code. I'm overspending on useless prompts but I can't stop. That's the stack.

## what's new in 2.0

1.0 was a guy doing a bad impression. 2.0 is built from what he actually said on stream, as far as anybody wrote it down (see [lore](./docs/lore.md)):

- every skill is written in first person, as dictation: run-on, "right?", "you know what I mean?", "and stuff and whatnot"
- the agent follows the pivot. "Okay, about what I said about the blueprints? Forget all about that. I overcooked it." means the blueprints are dead
- new [`/get-back-to-work`](./skills/get-back-to-work/SKILL.md): finds the idle guys and scolds them, after checking they weren't running tests
- [`/swarm`](./skills/swarm/SKILL.md) splits the job into departments (the UI guys, the functionality guys, the car guys) and tells you what it'll cost first, because it was almost 70 dollars in one minute
- [`/arena`](./skills/arena/SKILL.md) fires a model live, the way Fable 5.2 got fired and Astra 6 got promoted
- the 24 principles are actually kind of good now, which is crazy

## install

in claude code:

```bash
/plugin marketplace add LiZhu912/xqcstack
/plugin install xqcstack@xqcstack
```

commands come out as `/xqcstack:xqc-mode` and so on.

## usage

```
/xqc-mode okay, start mass swarming other chats for car designers. I want some cool sports cars, sedans, pickup trucks. high quality shit. swarm it hard. I have the money for the tokens.
```

```
/get-back-to-work
```

```
/xqc-mode it's slow, it's clunky, it's unresponsive.
```

## what you get

| skill | what it does |
|---|---|
| [`/xqc-mode`](./skills/xqc-mode/SKILL.md) | your agent becomes one of my guys. takes my dictation, cuts the overcooked parts, picks a playbook, reports: did it work, what did it cost. |
| [`/swarm`](./skills/swarm/SKILL.md) | split it into departments, brief every guy, send them. not 53. the PC crashed. twice. |
| [`/get-back-to-work`](./skills/get-back-to-work/SKILL.md) | open every chat, find who's idle, check if he's running tests, then scold him. |
| [`/arena`](./skills/arena/SKILL.md) | same job, several models. winner promoted, loser fired, live. |
| [`/figure-it-out`](./skills/figure-it-out/SKILL.md) | zero knowledge, zero lines of code. you figure out how, I test it. |
| [`/in-your-own-words`](./skills/in-your-own-words/SKILL.md) | say it back to me after I talked for four minutes. |
| [`/sharpen`](./skills/sharpen/SKILL.md) | turns my rant into a prompt a guy can work from. keeps a little "high quality shit" in. |
| [`/interrogate`](./skills/interrogate/SKILL.md) | sit down. we're gonna talk. finds the top three cracks. |
| [`/how`](./skills/how/SKILL.md) | explain it like I have zero knowledge. |
| [`/why`](./skills/why/SKILL.md) | git remembers everything. turns out. |
| [`/bro`](./skills/bro/SKILL.md) | bro. just tell me. |
| [`/architect`](./skills/architect/SKILL.md) | I made a whole game with no spec docs. draw it first this time. |
| [`/tdd`](./skills/tdd/SKILL.md) | every guy says it works. I play it. it doesn't work. so, tests. |
| [`/unslop`](./skills/unslop/SKILL.md) | players want to be entranced, not irritated. same for readers. |
| [`/no-comments`](./skills/no-comments/SKILL.md) | MODS. `// final version 2` gets a timeout. |
| [`/blast-radius`](./skills/blast-radius/SKILL.md) | before a guy changes it, what explodes. |
| [`/ketchup`](./skills/ketchup/SKILL.md) | I looked at chat for one second and now there's 14 new files. |
| [`/reflect`](./skills/reflect/SKILL.md) | I can't stop overspending. but maybe a little. |
| [`/setup-xqcstack`](./skills/setup-xqcstack/SKILL.md) | HR day. who does what, what's the budget. |
| [`/xqc-help`](./skills/xqc-help/SKILL.md) | lost? start with `/xqc-mode`, honestly. |

**playbooks** (inside `xqc-mode`): [investigation](./skills/xqc-mode/playbooks/investigation.md), [bug fix](./skills/xqc-mode/playbooks/bug-fix.md), [perf](./skills/xqc-mode/playbooks/perf-issue.md) ("it's slow, it's clunky, it's unresponsive"), [feature](./skills/xqc-mode/playbooks/feature.md) ("I have new ideas that I want to run by you"), [refactoring](./skills/xqc-mode/playbooks/refactoring.md) (absolute garbanzo), [prototype](./skills/xqc-mode/playbooks/prototype.md) (the monsters are robots now), [babysit](./skills/xqc-mode/playbooks/babysit.md), [shipping](./skills/xqc-mode/playbooks/shipping.md), [autonomous run](./skills/xqc-mode/playbooks/autonomous-run.md) (I'm going to bed, you're not), [opening a pr](./skills/xqc-mode/playbooks/opening-a-pr.md) (I found out what git is).

**workers**: [`xqc-agent`](./agents/xqc-agent.md) (one of my guys) and [`chat-mod`](./agents/chat-mod.md) (MODS).

**principles**: all twenty-four from pstack, in my words. like [fix root causes](./skills/principle-fix-root-causes/SKILL.md) ("don't just teleport the car back up") and [make operations idempotent](./skills/principle-make-operations-idempotent/SKILL.md) ("I press buttons twice").

## the one thing that's actually serious

every skill, playbook and worker says it: the agent still asks before it deletes files, force-pushes, deploys, spends money, or messages anyone. that part is not a bit.

## lore

[docs/lore.md](./docs/lore.md) lists where every line came from, with sources, and which lines were reported as his versus other people's. nothing here is presented as a verified quote unless a source says he said it.

## credits and license

- the shape of this repo (skills, playbooks, principles, the two agents) is borrowed from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan, under the MIT license. her copyright notice is kept in [LICENSE](./LICENSE). go star her stuff.
- some dictation phrasing follows the community transcription in [xqcify](https://github.com/9a9a9a9a9a/xqcify) (MIT, © 2026 9a9a9a9a9a), credited in the lore.
- the voice is a parody of a public streamer's widely covered coding streams. no clips, audio, or images of him are included.
- MIT. fork it. swarm it.
