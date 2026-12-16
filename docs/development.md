# Development

The commands on this page use the `agent` shortcut from [Get started](../README.md#3-run-your-first-task). Without it, type `.venv\Scripts\agent` from the project folder instead.

## Unit tests

```powershell
.venv\Scripts\python -m pytest
```

They use a scripted model, so they don't need the GPU. The web tools have their own tests: run `npm test` in `tools/web-search`. GitHub runs both on every pull request.

## Evals

`agent eval` runs the tasks in [evals/tasks.json](../evals/tasks.json) and checks the results in code. It runs the agent's tests itself rather than trusting the report. The tasks cover notes, web research, code, long documents, planted instructions, and tidying a folder. Add `"mode": "research"`, `"mode": "team"` or `"mode": "organize"` to a task to run it with that command.

Evals search the web far more than normal use, so they wait 15 seconds between searches. That adds several minutes to a full run. `agent eval --no-web` skips the tasks that search, which is the right choice when your change has nothing to do with the web. Each result is added to `evals/history.jsonl` with the commit and model, so you can tell whether a change helped.

A good way to improve the agent over time:

1. When a run goes wrong, add a task to `evals/tasks.json` that reproduces it.
2. Change a prompt, a limit, or a tool.
3. Run `agent eval` and compare the result with the history.

## Package versions

Setup installs the exact package versions in [constraints.txt](../constraints.txt), the ones the agent was tested with. To move to newer versions, upgrade them in `.venv`, run the tests and `agent eval`, then regenerate the file with `.venv\Scripts\python -m pip freeze --exclude-editable` and keep its header. SearXNG is pinned the same way in [docker-compose.yml](../docker-compose.yml). `agent --version` shows which version you're running.
