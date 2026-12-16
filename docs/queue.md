# Overnight queue

The commands on this page use the `agent` shortcut from [Get started](../README.md#3-run-your-first-task). Without it, type `.venv\Scripts\agent` from the project folder instead.

Line up tasks in a queue, then work through them in one go:

```powershell
agent queue add "Compare SQLite and DuckDB for local analytics"
agent queue add "How do heat pumps work in cold climates?" --mode team
agent queue add "Fix the failing tests" --mode run --project C:\code\my-app
agent queue add "agent memory" --mode moltbook --repeat
agent queue list
agent queue run
```

`--mode` is `research` (the default), `team`, `run`, or `moltbook` for a digest. `--repeat` keeps a task in the queue so it runs every time, which suits a nightly digest.

Each task is an ordinary run with its report in `runs/`. When the queue finishes, a summary file `runs/queue-<date>.md` lists every task, how it ended, and where its report is.

- One task failing doesn't stop the rest.
- Tasks run one at a time, with a minute between them so search engines get a rest.
- A task cut off by a crash or a restart carries on from its last completed step the next time the queue runs.
- `agent queue remove <number>` takes a task out, and `agent queue clear` removes the finished ones.

## Run it every night

```powershell
agent queue schedule 02:00
agent queue unschedule
```

This adds a task to Windows Task Scheduler that wakes the PC if it's asleep, and runs later if the PC was off at that time. Output goes to `.data\queue.log`. You must be signed in to Windows, Ollama must be running, and Docker Desktop too for tasks that search the web or run commands. A console window opens while it works.

Folder tidy-ups can't be queued, because their plan needs reading before anything is moved.
