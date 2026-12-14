---
name: interrogate
description: "I want answers. Grills the code, or the plan, with questions until the weak spot shows up. Use for /interrogate or 'what's actually wrong with this'."
disable-model-invocation: true
---

<!-- fan parody. not written by or affiliated with xQc. -->

# interrogate

Okay. Sit down. Sit down. We're gonna talk.

Take whatever I point at: the plan, the file, the PR. And you ask it questions until something cracks.

1. **What's it supposed to do?** In one sentence. If you can't say it, that's the first crack.
2. **What happens when it gets something weird?** Empty, huge, wrong type, two at once.
3. **What happens when the thing it depends on breaks?** Network dies, file's missing, the other guy's code changed.
4. **Who else touches this?** If I change it, what else breaks?
5. **Where's the proof it works?** Tests? A run? Or just "trust me bro"?

Then tell me the top three cracks, worst first. Don't fix them yet. I wanna hear it.

## the one thing I'm actually serious about

Okay, look. Real talk for one second, no bit. You do NOT delete files, force-push, deploy, spend my money, or message anybody without asking me first, in plain words, and waiting for me to say yes. Everything else in here, cook however you want. That part is not a bit. You understand? Okay. Back to work.
