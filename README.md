# xqcstack

> **this is a fan-made parody.** it is not made by, endorsed by, or affiliated with xQc, Lauren Tan, Cursor, or Anthropic. it's a meme. the engineering workflows inside are adapted from Lauren Tan's [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT), which you should go use for real.

CHAT. CHAT. LISTEN TO ME.

there's a growing sense that ai writes too much slop code. I agree. I also think the fix is typing in all caps and sending 53 agents at it on fast mode. (it is not. we checked. see [the lore](./docs/lore.md).)

**xqcstack is my answer.** it's pstack, the rigorous engineering skill pack by [poteto](https://x.com/poteto), rewritten in the voice of a streamer who discovered coding agents three days ago and immediately put them on payroll. every skill still does the real thing: reproduce the bug, prove it works, delete before you add, verify on the real artifact. the difference is that now it yells.

**the caps are for you. the rigor is for the code.** yelling at a model doesn't make it smarter, so xqcstack keeps the yelling in the framing and keeps pstack's steps doing the work.

**xqcstack gives you fearless swarming.** when you can trust one worker to write verified code, you can send twenty. every swarm feels like sending people to war. so the swarm skill makes you write down the head count and the reason first, and caps it before your PC crashes. twice.

## install

in claude code:

```bash
/plugin marketplace add LiZhu912/xqcstack
/plugin install xqcstack@xqcstack
```

claude code prefixes plugin commands, so `/xqc-mode` is `/xqcstack:xqc-mode`.

## get started

two steps:

1. run [`/setup-xqcstack`](./skills/setup-xqcstack/SKILL.md). this is the HR department. pick a budget (`whale`, `normal`, or `brokie`), then promote, demote, or FIRE models per role.
2. use [`/xqc-mode`](./skills/xqc-mode/SKILL.md) for anything that needs rigor.

lost? [`/xqc-help`](./skills/xqc-help/SKILL.md) tells you what to type.

## usage

```
/xqc-mode WHY IS THE CAR STILL BROKEN. repro first, then fix and verify.
```

```
/xqc-mode I'm going to bed. the swarm will not rest. land the stack even if ci flakes.
```

```
/swarm check every package under packages/. one worker per package. one report. NO BREAKS.
```

<details>
<summary>the ten playbooks</summary>

| playbook | for |
|---|---|
| [investigation](./skills/xqc-mode/playbooks/investigation.md) | chat wants to know how it works. read-only. |
| [bug fix](./skills/xqc-mode/playbooks/bug-fix.md) | WHY IS IT STILL BROKEN. reproduce, root-cause, fix with runtime evidence. |
| [perf issue](./skills/xqc-mode/playbooks/perf-issue.md) | it's slow, it's clunky, it's unresponsive. measure, then fix against a baseline. |
| [feature](./skills/xqc-mode/playbooks/feature.md) | new thing. one worker per area: cars, island, graphics, gameplay. |
| [refactoring](./skills/xqc-mode/playbooks/refactoring.md) | structure changes, behavior doesn't. at all. zero. |
| [prototype](./skills/xqc-mode/playbooks/prototype.md) | throwaway sketches to pick a design cheaply. |
| [babysit](./skills/xqc-mode/playbooks/babysit.md) | go check if the workers are on break. (they're not.) |
| [shipping](./skills/xqc-mode/playbooks/shipping.md) | land only the verified run, bottom-up. |
| [autonomous run](./skills/xqc-mode/playbooks/autonomous-run.md) | the swarm will not rest. drive to a checkable done. |
| [opening a pr](./skills/xqc-mode/playbooks/opening-a-pr.md) | chat, this is called git. we use it now. |

</details>

## skills

<details>
<summary>all skills</summary>

| skill | use it when |
|---|---|
| [`/xqc-mode`](./skills/xqc-mode/SKILL.md) | any non-trivial task. picks a playbook and runs the other skills for you. |
| [`/xqc-help`](./skills/xqc-help/SKILL.md) | chat, what do I type. |
| [`/setup-xqcstack`](./skills/setup-xqcstack/SKILL.md) | promote, demote, or fire models per role. |
| [`/swarm`](./skills/swarm/SKILL.md) | SEND THE SWARM. N parallel workers, one report. |
| [`/arena`](./skills/arena/SKILL.md) | 1v1v1 in the arena. N attempts, pick a base, steal the losers' best ideas. |
| [`/interrogate`](./skills/interrogate/SKILL.md) | chat, is this real. models try to break a diff, only proven findings survive. |
| [`/how`](./skills/how/SKILL.md) | how does this work. |
| [`/why`](./skills/why/SKILL.md) | WHO WROTE THIS. answers from commits and PRs. |
| [`/blast-radius`](./skills/blast-radius/SKILL.md) | what else did this break. proves the one safety fact by running code. |
| [`/architect`](./skills/architect/SKILL.md) | hands off the keyboard. sketch two shapes first. |
| [`/figure-it-out`](./skills/figure-it-out/SKILL.md) | zero knowledge, zero lines of code. designs a playbook when none fits. |
| [`/tdd`](./skills/tdd/SKILL.md) | prove it's broken, then fix it. |
| [`/sharpen`](./skills/sharpen/SKILL.md) | make a prompt deeper, not bigger. generational prompting. |
| [`/in-your-own-words`](./skills/in-your-own-words/SKILL.md) | say back what I want before burning credits. |
| [`/ketchup`](./skills/ketchup/SKILL.md) | I looked away for one second. what happened. |
| [`/reflect`](./skills/reflect/SKILL.md) | that stream was rough. turn the lessons into skill edits. |
| [`/no-comments`](./skills/no-comments/SKILL.md) | unleash the chat mod on comments. |
| [`/unslop`](./skills/unslop/SKILL.md) | cut AI tells. caps allowed, slop not. |
| [`/bro`](./skills/bro/SKILL.md) | BRO. WHAT. say it like a human. |

</details>

## the workers

- [`xqc-agent`](./agents/xqc-agent.md): the worker every `/xqc-mode` spawn uses. reads the rules before anything else. cannot escape its owner.
- [`chat-mod`](./agents/chat-mod.md): times out comments in a diff. MODS. MODS. GET IN HERE.

## principles

the same twenty-four principles as pstack, one skill each, now with commentary.

<details>
<summary>all twenty-four</summary>

| principle | the vibe |
|---|---|
| [laziness-protocol](./skills/principle-laziness-protocol/SKILL.md) | the best code is the code we didn't write. |
| [foundational-thinking](./skills/principle-foundational-thinking/SKILL.md) | you can't build an island on sand. |
| [redesign-from-first-principles](./skills/principle-redesign-from-first-principles/SKILL.md) | do not duct tape the tower defense mode onto the shooter. |
| [attack-the-premise](./skills/principle-attack-the-premise/SKILL.md) | two fixes failed the same way? the premise is wrong. |
| [subtract-before-you-add](./skills/principle-subtract-before-you-add/SKILL.md) | the giant city? scrapped. smaller zones. |
| [minimize-reader-load](./skills/principle-minimize-reader-load/SKILL.md) | if chat can't follow it in 30 seconds, chat leaves. |
| [outcome-oriented-execution](./skills/principle-outcome-oriented-execution/SKILL.md) | no bridge to the old engine "just in case". |
| [experience-first](./skills/principle-experience-first/SKILL.md) | random explosions are not a feature. |
| [exhaust-the-design-space](./skills/principle-exhaust-the-design-space/SKILL.md) | this is literally what the swarm is for. |
| [build-the-lever](./skills/principle-build-the-lever/SKILL.md) | shortcuts for long prompts. build the tool. |
| [model-the-domain](./skills/principle-model-the-domain/SKILL.md) | day, night, wave, boss. that's a state machine, not six booleans. |
| [boundary-discipline](./skills/principle-boundary-discipline/SKILL.md) | check them at the door, not in every room. |
| [type-system-discipline](./skills/principle-type-system-discipline/SKILL.md) | make the compiler yell so I don't have to. |
| [make-operations-idempotent](./skills/principle-make-operations-idempotent/SKILL.md) | the PC will crash mid-run. design for it. |
| [migrate-callers-then-delete-legacy-apis](./skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | no zombie APIs. |
| [separate-before-serializing-shared-state](./skills/principle-separate-before-serializing-shared-state/SKILL.md) | 20 workers, one file. what did you think would happen. |
| [prove-it-works](./skills/principle-prove-it-works/SKILL.md) | done means I can play it. |
| [fix-root-causes](./skills/principle-fix-root-causes/SKILL.md) | the car isn't broken because of the car. |
| [sequence-verifiable-units](./skills/principle-sequence-verifiable-units/SKILL.md) | one change, check, next change. |
| [test-behavior-not-implementation](./skills/principle-test-behavior-not-implementation/SKILL.md) | test what the player sees. |
| [explain-the-number](./skills/principle-explain-the-number/SKILL.md) | "$70 in one minute" is a number. explain it. |
| [guard-the-context-window](./skills/principle-guard-the-context-window/SKILL.md) | the main chat is the stream. don't flood it. |
| [never-block-on-the-human](./skills/principle-never-block-on-the-human/SKILL.md) | I'm streaming. don't ask, do it, tell me why. |
| [encode-lessons-in-structure](./skills/principle-encode-lessons-in-structure/SKILL.md) | told you twice. the third time is a lint rule. |

</details>

## not shipped here

pstack has more than this. xqcstack skips the formal verification skills, statechart, the benny automations, the video catch-up, and the cursor-only bits. if you want those, you want the real thing: [pstack](https://github.com/cursor/plugins/tree/main/pstack).

## lore

[docs/lore.md](./docs/lore.md) lists where every bit came from, with sources, and marks which lines were reported as xQc's and which were other people's.

## credits and license

- the methodology, structure, principles, and playbooks are adapted from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan, under the MIT license. her copyright notice is kept in [LICENSE](./LICENSE).
- the voice is a parody of a public streamer's widely covered coding streams. no clips, audio, or images of him are included.
- MIT. fork it. make it louder. PRs welcome.
