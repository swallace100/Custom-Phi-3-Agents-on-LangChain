# Troubleshooting

The commands on this page use the `agent` shortcut from [Get started](../README.md#3-run-your-first-task). Without it, type `.venv\Scripts\agent` from the project folder instead.

| What you see | What to do |
| --- | --- |
| `agent` is not recognized | The shortcut only lasts until you close the terminal. [Set it again](../README.md#3-run-your-first-task). |
| Ollama isn't running | Start the Ollama app. |
| SearXNG isn't running | Start Docker Desktop. If the message comes back, run `docker compose up -d` in the project folder. |
| Docker isn't running | Start Docker Desktop. `agent run` needs it, and so does any task that searches the web. |
| Setup says `.venv` uses an older Python | Delete the `.venv` folder, install Python 3.13 or later, and run setup again. |
| PowerShell says running scripts is disabled when you run `opencode` | Use `opencode.cmd` instead. |
| PowerShell says running scripts is disabled when it opens | This blocks your PowerShell profile, including a shortcut saved there. Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` to allow your own scripts. |
| The report says searches failed | Search engines block a client that asks too often, usually for under an hour. Wait, then try again. See [Search limits](research.md#search-limits). |
| The agent doesn't find something in your notes | Run `agent index` and check whether it skipped the file, then try `agent search "words from the file"`. See [Your notes](notes.md). |
| A run stopped partway | Run `agent runs` to find its ID, then `agent resume <run id>`. |
| A report says it hit a limit | Split the task into smaller ones, or raise the time limit with `--max-minutes`. |
| The nightly queue didn't run | You must be signed in to Windows with Ollama running. Check `.data\queue.log`, and see [Overnight queue](queue.md#run-it-every-night). |

For anything else, `trace.jsonl` in the run's folder records every step the agent took.
