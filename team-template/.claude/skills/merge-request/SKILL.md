---
name: merge-request
description: Put the user in the team's merge queue so they get a turn to merge their branch into main, or show where they are in it. Use when the user wants to merge, land, push or share their work with the team, or asks about the queue or whose turn it is.
---

# Join the merge queue

The team merges into `main` one person at a time. This skill gets the user in line. The merge itself happens later with `/land`, when it's their turn.

1. **Check setup.** Run `git config core.hooksPath` and `git config hackathon.name`. If the hooks path isn't `.githooks` or no name is set, follow the `/setup` skill first, then continue here.

2. **Make sure they're on their own branch.** If the current branch is `main`, create one first (`git switch -c <their-name>`), carrying their changes along. Never commit on `main`.

3. **Save their work.** If `git status` shows changes, commit them on their branch with a short message describing them. Pushing the branch is optional but gives teammates a backup: `git push -u origin HEAD`.

4. **Join.** Run `scripts/queue.sh join`. It prints the queue.

5. **Tell the user** their position and who has the turn now, in one or two lines. Then:
   - If it's already their turn, offer to start `/land` now.
   - Otherwise, say they can keep working, and that you'll tell them when their turn comes (a prompt hook announces it).

If they're already in the queue, `join` changes nothing and just shows the status, so this skill is also the way to check the queue.

To leave the queue: `scripts/queue.sh leave`.
