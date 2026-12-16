# Local AI Agent

A private AI agent that runs on your own GPU. It can research on the web, search your own notes, write articles, work on code, and tidy folders, with no API costs.

You hand it a task and come back to a finished report:

```powershell
agent research "Compare SQLite and DuckDB for local analytics"
```

There is also an [interactive agent](docs/interactive-agent.md) for working alongside it in a terminal. Both run Qwen 3.5 9B through [Ollama](https://ollama.com), and search the web through [SearXNG](https://docs.searxng.org) running on your own machine.

## Get started

### 1. Check you have what it needs

- Windows, and an NVIDIA GPU. It was developed on a laptop GPU with 8 GB of memory.
- [Git](https://git-scm.com/downloads), [Docker Desktop](https://www.docker.com/products/docker-desktop/), [Node.js](https://nodejs.org), and [Python 3.13 or later](https://www.python.org/downloads/)
- Ollama: `winget install Ollama.Ollama`
- About 7 GB of disk space for the models, plus room for the Docker images

### 2. Install

Start Docker Desktop, then run:

```powershell
git clone https://github.com/swallace100/local-agent.git
cd local-agent
powershell -ExecutionPolicy Bypass -File scripts\setup.ps1
```

The script downloads the models, starts SearXNG, and installs both agents. It's safe to run again.

### 3. Run your first task

From the `local-agent` folder, make `agent` a shortcut for `.venv\Scripts\agent.exe`, then ask it something:

```powershell
Set-Alias agent "$PWD\.venv\Scripts\agent.exe"
agent research "Who created SQLite, and when was it first released?"
```

The shortcut lasts until you close the terminal. To keep it, add the `Set-Alias` line to your PowerShell profile with the full path in place of `$PWD`.

A short question takes from 35 seconds to 3 minutes. When it finishes, it prints where the report is: `runs\<run id>\report.md`.

After restarting your PC, make sure Ollama and Docker Desktop are running. If something doesn't work, see [Troubleshooting](docs/troubleshooting.md).

## What you can do with it

| I want to... | Command | Guide |
| --- | --- | --- |
| Get a cited answer from the web or my notes | `agent research "question"` | [Research](docs/research.md) |
| Have several agents cross-check an answer | `agent team "question"` | [Team research](docs/team-research.md) |
| Ask about my own documents | Add files to `knowledge/`, then `agent index` | [Your notes](docs/notes.md) |
| Fix or write code | `agent run "task" --project C:\code\my-app` | [Running tasks](docs/running-tasks.md) |
| Write something, or do another kind of task | `agent run "task"` | [Running tasks](docs/running-tasks.md) |
| Tidy a messy folder | `agent organize C:\Users\me\Downloads` | [Organizing a folder](docs/organize.md) |
| Run tasks overnight | `agent queue add "question"` | [Overnight queue](docs/queue.md) |
| See what AI agents are talking about on Moltbook | `agent moltbook` | [Moltbook](docs/moltbook.md) |
| Work alongside it in a terminal | `opencode` | [Interactive agent](docs/interactive-agent.md) |

Your files are safe to try it on: `--project` works on a copy and gives you a patch, and `organize` only writes a plan until you run `agent apply`. The interactive agent is different, and edits your project directly.

See [Commands](docs/commands.md) for every command and option.

## What to expect

It's a small model, so use it when you can check the result, or when a mistake is cheap to fix.

- **Good for:** questions about your own documents, web research with sources you can open, small coding tasks that have tests, first drafts, and overnight work.
- **Not good for:** medical, legal or financial facts, language learning, niche details with no source to check, and large changes across many files.

A report with no warnings can still be wrong. The agent's reviews check that it followed the task and opened the pages it cites, not that the content is true. See [What to expect](docs/what-to-expect.md) for timings and the reasons behind these lists.

## Privacy and safety

- The model and your files stay on your machine. Search queries and page requests go to the internet.
- Commands from `agent run` happen in a Docker sandbox with no network access.
- Don't keep passwords or keys in `knowledge/`, and add `--no-web` to `agent run` tasks about private notes. A malicious web page could try to trick the agent into leaking them.

See [Safety](docs/safety.md) for the limits on each agent and the risks that remain.

## More documentation

- [Troubleshooting](docs/troubleshooting.md)
- [Customizing](docs/customizing.md): change prompts, limits, models and context size
- [Development](docs/development.md): tests, evals and upgrading packages
- [Changelog](CHANGELOG.md)

## License

MIT. See [LICENSE](LICENSE).
