# Team project

## The task

<!-- Organizers: describe the hackathon task here, or point to TASK.md. -->

## How to run

<!-- Organizers: the exact command(s) to start the app, and how to open it (URL, window). -->

## How to check it by hand

<!-- Organizers: what a person should look at to see whether it works. -->

## Team workflow (merge queue)

Three people work on this repo at once, each with their own Claude Code session on their own branch.

- **First time in a clone** (no `git config hackathon.name`): run `/setup` before anything else.
- **Never commit or push to `main` directly.** Work on your own branch.
- **To share work:** use `/merge-request` to join the merge queue. When it's your turn, a prompt hook will say so; then run `/land`.
- **`/land`** merges the latest `main` into your branch and adapts your code to teammates' changes. You test by hand, then it pushes to `main` and passes the turn on.
- **Only one person lands at a time.** A git pre-push guard refuses pushes to `main` from anyone without the turn. Never bypass it.
- **Queue display:** desktop-app users get the `merge-queue-panel` side panel (`/merge-queue` reopens it); terminal users get a status line. Both come from `/setup`.
- **Don't edit the `merge-queue` branch** by hand. Use `scripts/queue.sh` (`status`, `join`, `leave`, `done`).
- **Notices from the prompt hook start with "MERGE QUEUE:".** Pass them on to the user briefly. When teammates land work, don't merge it mid-task unless the user asks; it comes in at the next `/land`.
- **Keep turns short (about 15 minutes) and merge often.** Small merges are much easier to reconcile.
