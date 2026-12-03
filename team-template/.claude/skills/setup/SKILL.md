---
name: setup
description: One-time setup for a teammate's clone of the team repo - asks their name, turns on the merge queue and push guard, and creates their own branch off the latest main. Use when the user runs /setup, is starting on the team repo, or the merge queue says no name is set.
---

# Set up this clone for the team

Each teammate runs this once, in their own clone, before starting work.

## 1. Check what's already done

Run:
- `git config hackathon.name`
- `git config core.hooksPath`
- `git rev-parse --abbrev-ref HEAD`

If a name is set, the hooks path is `.githooks` and the current branch isn't `main`, setup is already complete. Tell the user their name and branch and stop. If only some of it is done, do only the missing steps.

## 2. Ask for their name

Ask the user what name their teammates know them by, for example "Ana" or "Ben K". It appears in the queue and in notices to teammates. **Wait for their answer.** Don't guess it from git config or the system.

Then check the name isn't already taken by a teammate. Run `git fetch origin`, then:
- `git branch -r` for existing teammate branches
- `scripts/queue.sh status` for names in the queue

If someone already uses that name, ask for a different one, for example with a last initial.

## 3. Make sure git can commit

If `git config user.name` or `git config user.email` is empty, ask the user which name and email their commits should use. Mention that GitHub's private no-reply address works. Set them for this repo only with `git config user.name ...` and `git config user.email ...`. Don't make up an email.

## 4. Turn on the queue

Run `scripts/queue.sh setup "<name>"`. It saves their queue name and turns on the guard that blocks pushes to `main` unless it's their turn.

## 5. Create their branch

The branch name is the name in lowercase with spaces as hyphens and no other punctuation, e.g. "Ben K" becomes `ben-k`.

1. `git switch main && git pull --ff-only origin main`.
   - If they have uncommitted changes, stop and ask what to do with them first.
   - If they already have a branch, ask whether to keep it instead.
2. `git switch -c <branch>`.
3. `git push -u origin <branch>`. This makes the branch name visible to teammates and gives them a backup.

## 6. Confirm

Tell the user, in a few lines:
- their queue name and branch
- that pushes to `main` now only work during their turn
- the loop: work here, `/merge-request` when they have something to share, `/land` when Claude says it's their turn

If Claude Code asked whether to trust this folder or allow its hooks, remind them to allow it. The hook is what tells them when it's their turn.
