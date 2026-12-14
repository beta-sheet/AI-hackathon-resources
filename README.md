# AI-hackathon-resources

Templates, skills and test files for a Mobley-Hayes lab AI hackathon.

## Making a team repo

For each team, create an empty repo, copy the template in, add the task and push. For example, with the GitHub CLI:

```bash
gh repo create MobleyLab/hackathon-team-1 --private --clone
```

```bash
cp -R team-template/. hackathon-team-1/
```

Then, in the new repo:
1. Fill in "The task" in `CLAUDE.md` (for example from `challenge-tasks/`). The template already has a starter app (a PDB viewer) and its "How to run" and "How to check it by hand" sections; update those if you add your own starter code.
2. Commit and push to `main`. The guard isn't active in your clone until you run `scripts/queue.sh setup`, so this push goes straight through.
3. Add the team members as collaborators with write access.

Participants need git, bash, and Claude Code running locally (desktop app or CLI). Cloud sessions aren't supported, because testing by hand needs the app on your own machine.

## `team-template/`: starter repo with a Claude merge queue

Each person works in their own Claude Code session on their own branch, and the team merges into `main` one at a time:

- **`/setup`** (once per person): asks your name, creates your branch, and adds a live queue view (a desktop-app side panel or a CLI status line).
- **`/merge-request`**: commits your work and puts you in the queue.
- **`/land`** (on your turn, which Claude announces): merges the latest `main`, reconciles it with your work, lets you test by hand, then pushes to `main`.

A git pre-push guard refuses pushes to `main` from anyone who doesn't hold the turn. The queue lives on a `merge-queue` git branch, so it needs no server or GitHub Actions.

## `challenge-tasks/`

Example tasks for teams to tackle: setting up protein-ligand systems (CDK2 with new ligands, PFKFB3) for MD simulations.

## Additional information

### Files in the team template

| File | Purpose |
|---|---|
| `app/` | Starter web app: enter a PDB ID, see the structure in 3D (`python3 app/server.py`, stdlib only) |
| `.claude/launch.json` | Lets Claude open the app in the desktop app's built-in browser |
| `scripts/queue.sh` | The queue (`setup`, `join`, `status`, `turn`, `done`, `leave`, `remove`, `hook`, `statusline`, `json`) |
| `.githooks/pre-push` | Blocks pushes to `main` without the turn |
| `.claude/settings.json` | Prompt hook that announces your turn and teammates' landings |
| `.claude/skills/setup/` | `/setup` skill: one-time name, queue and branch setup |
| `.claude/skills/merge-request/` | `/merge-request` skill |
| `.claude/skills/land/` | `/land` skill |
| `tools/merge-queue-panel/` | Desktop-app side panel plugin (installed per person by `/setup`; refreshes every 30 s) |
| `.gitignore` | Keeps each person's `.claude/settings.local.json` (status line, panel) out of git |
| `CLAUDE.md` | Task, how to run, how to check by hand (fill in), plus workflow rules |
| `README.md` | Participant guide |

### Testing the kit

`tests/test-queue.sh` simulates teammates against a local bare repo. It checks joining, races, turn order, the push guard, landing and the hook notices.

```bash
tests/test-queue.sh
```
