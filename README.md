# AI hackathon team template

A starter repo for teams of about three, each working in their own Claude Code session on their own branch. Teammates merge into `main` one at a time through a merge queue that Claude helps run.

| Folder | What it is |
|---|---|
| `app/` | The starter app: a web page that asks for a PDB ID and shows the structure in 3D. Teams build on this. |
| `merge-queue/` | The merge queue: script, push guard, desktop panel and tests. Reusable as is. |
| `.claude/` | The Claude Code skills (`/setup`, `/merge-request`, `/land`) and settings that drive the queue. |
| `challenge-tasks/` | The tasks for this hackathon. The only hackathon-specific folder: replace it for another event. |

## Making a team repo (organizers)

1. On GitHub, click **Use this template** (or fork the repo) to make one repo per team, e.g. `hackathon-team-1`. A template copy can be private; a fork of a public repo stays public.
2. In the team's repo, fill in "The task" in `CLAUDE.md`, for example by pointing to a file in `challenge-tasks/`. Commit and push to `main`. The push guard isn't active in your clone until you run `/setup`, so this goes straight through.
3. Add the team members as collaborators with write access.

Participants need git, bash, Python 3 and Claude Code running locally (desktop app or CLI). Cloud sessions aren't supported, because testing by hand needs the app on your own machine.

## Working as a team (participants)

1. Clone your team's repo and open the folder in Claude Code. If it asks whether to trust the folder, allow it: the queue's turn notices depend on it.
2. Type **`/setup`**. Claude asks your name, creates your own branch, turns on the push guard and adds a live view of the queue (a side panel in the desktop app, a status line in the terminal). It ends with an overview of the commands you can use.
3. **Work** on your branch with Claude. Start the app with `python3 app/server.py` and open http://localhost:8000, or ask Claude to.
4. **`/merge-request`** when you have something to share. Claude commits your work with a message it writes and puts you in the queue. Keep working while you wait.
5. **`/land`** when Claude says it's your turn. Claude merges the latest `main`, fits your work to your teammates' changes, fixes obvious breakage and opens the app with a short checklist. You test and give feedback. When you give the green light, Claude pushes to `main` and passes the turn on.

Rules:
- **Never push to `main` yourself.** A git pre-push guard refuses pushes from anyone who doesn't hold the turn.
- **Keep turns short (about 15 minutes) and merge often.** If you're stuck, give up the turn with `merge-queue/queue.sh leave` and rejoin later.
- **If someone's turn is stuck** and the team agrees: `merge-queue/queue.sh remove "<name>"`.

## `challenge-tasks/`

The tasks for this hackathon: setting up protein and protein-ligand systems (CDK2 with new ligands, PFKFB3, Spruce preparation and docking) for MD simulations.

## Additional information

### Files

| File | Purpose |
|---|---|
| `app/server.py` | App server, Python standard library only. `GET /api/structure/<PDB ID>` downloads from the RCSB. |
| `app/static/` | The page (`index.html`, `app.js`, `style.css`), drawn with 3Dmol.js |
| `merge-queue/queue.sh` | The queue (`setup`, `join`, `status`, `turn`, `done`, `leave`, `remove`, `hook`, `statusline`, `json`) |
| `merge-queue/githooks/pre-push` | Blocks pushes to `main` without the turn |
| `merge-queue/panel/` | Desktop-app side panel plugin (installed per person by `/setup`; refreshes every 30 s) |
| `merge-queue/tests/test-queue.sh` | Simulated teammates against a local bare repo |
| `.claude/settings.json` | Prompt hook that announces your turn and teammates' landings |
| `.claude/skills/` | `/setup`, `/merge-request` and `/land` |
| `.claude/launch.json` | Lets Claude open the app in the desktop app's built-in browser |
| `CLAUDE.md` | The task (fill in), how to run and check the app, and the team workflow rules for Claude |
| `.gitignore` | Keeps each person's `.claude/settings.local.json` (status line, panel) out of git |

More on how the queue works: [merge-queue/README.md](merge-queue/README.md).

### Testing the merge queue

`merge-queue/tests/test-queue.sh` simulates four teammates against a local bare repo. It checks joining, races, turn order, the push guard, landing, the hook notices, the status line and the panel's JSON.

```bash
merge-queue/tests/test-queue.sh
```
