# AI-hackathon-resources

Templates, skills and test files for a Mobley-Hayes lab AI hackathon.

## `team-template/`: starter repo with a Claude merge queue

Teams of about three each work in their own Claude Code session, on their own branch. They merge into `main` one at a time:

0. **`/setup`** (once per person) asks your name, turns on the queue and push guard, creates your branch, and sets up a live queue view: a side panel in the desktop app, or a status line in the terminal CLI.
1. **`/merge-request`** commits your work with a message Claude writes and puts you in the team's queue with a one-line summary. The queue is a file on a `merge-queue` git branch, so it needs no server or GitHub Actions.
2. **When it's your turn,** a Claude Code prompt hook announces it in your session.
3. **`/land`:**
   - pulls the latest `main`
   - has Claude reconcile your work with teammates' changes and explain them
   - starts the app so you can test by hand
   - pushes to `main` and passes the turn on
4. **A git pre-push guard** refuses pushes to `main` from anyone who doesn't hold the turn.

| File | Purpose |
|---|---|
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

### Making a team repo

For each team, create an empty repo, copy the template in, add the task and push. For example, with the GitHub CLI:

```bash
gh repo create MobleyLab/hackathon-team-1 --private --clone
```

```bash
cp -R team-template/. hackathon-team-1/
```

Then, in the new repo:
1. Fill in the "The task", "How to run" and "How to check it by hand" sections of `CLAUDE.md`, and add starter code.
2. Commit and push to `main`. The guard isn't active in your clone until you run `scripts/queue.sh setup`, so this push goes straight through.
3. Add the team members as collaborators with write access.

Requirements for participants: git, bash, and Claude Code running locally (desktop app or CLI). Cloud sessions aren't supported, because testing by hand needs the app on your own machine.

### Testing the kit

`tests/test-queue.sh` simulates three teammates against a local bare repo. It checks joining, races, turn order, the push guard, landing and the hook notices.

```bash
tests/test-queue.sh
```
