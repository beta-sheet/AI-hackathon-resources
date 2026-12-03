# Team repo: how to work together

Each of you runs your **own Claude Code session on your own laptop** (the desktop app or the `claude` CLI), on your **own branch** of this repo. You share work by merging into `main` **one person at a time**, through a merge queue.

## One-time setup (each person)

1. Clone the repo (use your team's repo URL):

   ```bash
   git clone <your team's repo URL>
   ```

   ```bash
   cd <repo folder>
   ```

2. Open this folder in Claude Code. If it asks whether to trust the folder, allow it: the queue's turn notices depend on it.

3. Type **`/setup`**. Claude will:
   - ask your name (use one your teammates will recognize)
   - turn on the queue, plus a guard that blocks pushes to `main` unless it's your turn
   - create your own branch from the latest `main`
   - set up a live view of the queue: a **side panel** in the desktop app (it appears in your next session), or a **status line** in the terminal. Both refresh every 30 seconds.

4. Start working.

Without Claude, the same setup is `scripts/queue.sh setup "Your Name"` followed by `git switch -c your-name`.

## The loop

1. **Work** on your branch with Claude.
2. **When you have something worth sharing,** type `/merge-request`. Claude commits your work with a message it writes, adds a one-line summary for your teammates, and puts you in the queue. You can keep working.
3. **When it's your turn,** Claude tells you (or check with `scripts/queue.sh status`). Type `/land`. Claude will:
   - pull the latest `main` and fit your work together with your teammates' changes
   - summarize what they changed
   - start the app and give you a short checklist to test by hand
4. **Test it.** Tell Claude what's broken and fix it together. When it works, say so.
5. **Claude pushes to `main`** and passes the turn to the next person.

When teammates land work, Claude mentions it. You get their changes at your next `/land`, or right away if you ask Claude to merge `main` now.

## Rules

- **Never push to `main` yourself.** Always go through `/land`.
- **Keep turns short (about 15 minutes).** If you're stuck, give up the turn with `scripts/queue.sh leave` and rejoin later.
- **Merge small and often.** A two-hour branch makes for a painful turn.
- **If someone's turn is stuck** and the team agrees: `scripts/queue.sh remove "<name>"`.

## Queue commands

| Command | What it does |
|---|---|
| `scripts/queue.sh status` | Who's in line, who has the turn and for how long |
| `scripts/queue.sh join` | Get in line (what `/merge-request` does) |
| `scripts/queue.sh leave` | Leave the line |
| `scripts/queue.sh done` | End your turn after landing (`/land` does this) |
