### Opening a PR

Invoked at the end of every other playbook. chat, this is called git. we use it now.

Work from a git worktree off trunk. keep unrelated work out. rebase into small landable commits. run **unslop** over the prose and **no-comments** over the diff before commit.

Title: `type(scope): subject`, naming a real symbol when one carries the change. not "FIXED IT FINALLY". Body: a one-minute briefing under 40 lines with these `##` headings in order, empty ones dropped: `## Why`, `## What changed`, `## Scope`, `## Tradeoffs` (only rejected alternatives a reviewer would ask about), `## Blast Radius`, `## Verification`.

Stack follow-ups by base branch. Open PRs ready, not draft: `gh pr create` without `--draft`. Opening a PR does not start a babysit.
