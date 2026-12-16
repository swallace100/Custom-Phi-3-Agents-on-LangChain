# Running tasks

The commands on this page use the `agent` shortcut from [Get started](../README.md#3-run-your-first-task). Without it, type `.venv\Scripts\agent` from the project folder instead.

Use `agent run` for code, files and writing. For questions, [`agent research`](research.md) is usually the better choice.

```powershell
agent run "Fix the failing tests" --project C:\code\my-app
agent run "Write a packing list for a three-day hike" --no-web
```

## Working on your code

With `--project`, the agent works on a copy of your folder and never changes the original. To keep its changes, run this from your project folder:

```powershell
git apply -p2 <path to changes.patch>
```

The agent prints the full command, with the path filled in, when the run ends.

## What a run leaves behind

Each run gets a folder in `runs/` containing:

| File            | Contents                                                         |
| --------------- | ---------------------------------------------------------------- |
| `report.md`     | The result, with any warnings from the agent's checks at the top |
| `changes.patch` | Code changes, when you used `--project`                          |
| `result.json`   | Status, steps used, revisions, and time taken                    |
| `trace.jsonl`   | Every step the agent took, for debugging                         |
| `workspace/`    | Any files the agent wrote                                        |

If a run is cut off by a crash or a reboot, `agent resume <run id>` continues it from its last completed step. `agent runs` lists the IDs.

## How a run works

```
plan -> work <-> tools
          |
        review -- problems found --> back to work (at most 2 times)
          |
        report
```

1. **Plan:** the model writes a short plan.
2. **Work:** the model calls tools until it has a result. The result is its final reply, or a file it hands in with `finish_with_file`.
3. **Review:** code checks that every URL cited was actually opened. Then the model checks whether the result does what the task asked, given which tools it used, which files it wrote, and the last command's output. Any problems go back to the agent to fix.
4. **Report:** the result is saved, with warnings for anything the reviews couldn't resolve. If the agent left files in its workspace, the report lists them.

Limits keep a run from going on forever: 30 steps, 45 minutes, and 3 sections of any one web page. The agent is warned as it nears the step limit. If it hits a limit, it writes up what it has and the report says so. Every step is saved, so `agent resume` can pick up after a crash or a reboot.

When the conversation outgrows the context window, the oldest tool results are left out of what the model sees. The run measures how full the window is from the token counts Ollama reports, so this works the same for prose, code and other languages.

## Tools

| Tool                                                 | What it does                                          |
| ---------------------------------------------------- | ----------------------------------------------------- |
| `knowledge_search`                                   | Searches your files in `knowledge/`                   |
| `web_search`, `web_read_page`                        | Searches the web, and reads pages, PDFs and Word files as clean text |
| `list_files`, `read_file`, `write_file`, `edit_file` | Work with files in the run's workspace only           |
| `finish_with_file`                                   | Hands in a workspace file as the final result         |
| `run_command`                                        | Runs a command in the sandbox (see [Safety](safety.md)) |
