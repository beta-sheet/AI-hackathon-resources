# AI hackathon team template

A starter repo for teams of about three, each working in their own Claude Code session on their own branch. Teammates merge into `main` one at a time through a merge queue that Claude helps run.

## Quick start

1. **Get the repo.** Fork it on GitHub (or click **Use this template**), or clone your team's copy:

   ```bash
   git clone <your team's repo URL>
   ```

2. **Open the folder in Claude Code** (desktop app or `claude` in a terminal). If it asks whether to trust the folder, allow it.
3. **Type `/start`.** Claude asks your name, creates your branch, sets up the queue, and explains how `/commit` and `/land` work.

You need git, bash, Python 3 and Claude Code running on your own machine. Cloud sessions aren't supported, because testing by hand needs the app on your laptop.

## How it works

- **Work** on your own branch with Claude. Start the app with `python3 app/server.py` and open http://localhost:8000, or ask Claude to.
- **`/commit`** when you have something to share: Claude commits your work and puts you in the queue.
- **`/land`** when Claude says it's your turn: Claude brings in teammates' work, fixes obvious breakage and opens the app for you to test. When you give the green light, it pushes to `main` and passes the turn on.

Never push to `main` yourself: a git pre-push guard refuses it without the turn. Keep turns short (about 15 minutes) and merge often.

| Folder | What it is |
|---|---|
| `app/` | The starter app: a web page that asks for a PDB ID and shows the structure in 3D. Teams build on this. |
| `merge-queue/` | The merge queue: script, push guard, desktop panel and tests. See [merge-queue/README.md](merge-queue/README.md). |
| `.claude/` | The Claude Code skills (`/start`, `/commit`, `/land`) and settings that drive the queue. |
| `challenge-tasks/` | The tasks for this hackathon. The only hackathon-specific folder: replace it for another event. |

## Making team repos (organizers)

1. Make one copy per team, e.g. `hackathon-team-1`, with **Use this template** or a fork. A template copy can be private; a fork of a public repo stays public.
2. In each copy, fill in "The task" in `CLAUDE.md`, for example by pointing to a file in `challenge-tasks/`, and push to `main`. The push guard isn't active in your clone until you run `/start`, so this goes straight through.
3. Add the team members as collaborators with write access.

## `challenge-tasks/`

The tasks for this hackathon: setting up protein and protein-ligand systems (CDK2 with new ligands, PFKFB3, Spruce preparation and docking) for MD simulations.
