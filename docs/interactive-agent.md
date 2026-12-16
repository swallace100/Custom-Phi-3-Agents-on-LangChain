# Interactive agent

The interactive agent works alongside you in a terminal. It uses [OpenCode](https://opencode.ai) with the same local model and web tools as the unattended agent.

Open a terminal in any project folder and run `opencode`. It starts in `build` mode. Press **Tab** to switch:

| Mode       | Use it for                               | Can run commands? |
| ---------- | ---------------------------------------- | ----------------- |
| `build`    | Writing and fixing code, with web access | Asks you first    |
| `plan`     | Discussing an approach; can't edit files | Asks you first    |
| `research` | A cited report on a question             | No                |
| `writer`   | A researched, self-edited article        | No                |

If PowerShell says running scripts is disabled, use `opencode.cmd` instead.

It edits your files directly, so use version control. See [Safety](safety.md#interactive-agent).

## How the two agents differ

|                     | Unattended agent                                                                           | Interactive agent                                                               |
| ------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| Use it for          | Handing off a task and coming back to the result                                           | Working alongside it in a terminal                                              |
| Built with          | [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview), in [agent/](../agent/) | [OpenCode](https://opencode.ai), configured in [opencode.jsonc](../opencode.jsonc) |
| Searches your notes | Yes                                                                                        | No                                                                              |
| Runs commands       | In a Docker sandbox with no network                                                        | On your machine, after asking you                                               |
| Changes your code   | No. It works on a copy and gives you a patch                                               | Yes, directly                                                                   |
