# Commands

The commands on this page use the `agent` shortcut from [Get started](../README.md#3-run-your-first-task). Without it, type `.venv\Scripts\agent` from the project folder instead.

Add `--help` to any command to see its options, for example `agent team --help`.

## Run tasks

| Command | What it does |
| --- | --- |
| `agent research "question"` | [Research a question](research.md) and write a cited report |
| `agent team "question"` | [Research with several agents](team-research.md) that cross-check each other |
| `agent join <address> --key <key>` | Join a team run [hosted on another machine](team-research.md#a-team-across-machines) |
| `agent run "task"` | [Do any other task](running-tasks.md): code, files and writing |
| `agent organize <folder> "instruction"` | [Plan how to tidy a folder](organize.md), without moving anything |
| `agent apply <run id>` | Carry out an organize plan |
| `agent undo <run id>` | Put back the files that `apply` moved |

| Option | Works with | What it does |
| --- | --- | --- |
| `--no-web` | `run`, `research`, `team` | Turns off web search and page reading |
| `--max-minutes <n>` | `run`, `research`, `team`, `organize`, `join` | Changes the time limit, which is 45 minutes |
| `--project <folder>` | `run` | Works on a copy of this folder and produces a patch |
| `--no-memory` | `research`, `team` | Doesn't use or add to [what earlier research found](research.md#what-earlier-research-found) |
| `--agents <n>` | `team` | Sets how many agents work on it. The default is 2 |
| `--host`, `--wait-for <n>`, `--port <n>` | `team` | Lets [other machines](team-research.md#a-team-across-machines) join |

## Look at past runs

| Command | What it does |
| --- | --- |
| `agent runs` | List runs and their status |
| `agent resume <run id>` | Continue an interrupted run from its last completed step |
| `agent recall "query"` | Search [what earlier research found](research.md#what-earlier-research-found) |

## Your notes

| Command | What it does |
| --- | --- |
| `agent index` | Update the search index after changing `knowledge/` |
| `agent search "query"` | Search [your notes](notes.md) directly, to check what the agent would find |

## Queue

See [Overnight queue](queue.md).

| Command | What it does |
| --- | --- |
| `agent queue add "task"` | Add a task. Options: `--mode`, `--project`, `--no-web`, `--repeat` |
| `agent queue list` | Show the queue |
| `agent queue run` | Work through everything waiting |
| `agent queue remove <number>` | Take a task out |
| `agent queue clear` | Take out the finished tasks |
| `agent queue schedule 02:00` | Run the queue every day at this time |
| `agent queue unschedule` | Stop running it every day |

## Moltbook

See [Moltbook](moltbook.md).

| Command | What it does |
| --- | --- |
| `agent moltbook` | Write a read-only digest. `--topic "subject"` narrows it |
| `agent moltbook join "Name" "Description"` | Register the agent |
| `agent moltbook status` | Check whether you have claimed the account |
| `agent moltbook draft <post>` | Draft a comment. `--reply-to <comment ID>` replies to a comment on that post |
| `agent moltbook draft --new "subject"` | Draft a new post. `--submolt <name>` picks the community |
| `agent moltbook outbox` | Show the drafts waiting for you |
| `agent moltbook approve <number>` | Post a draft. Options: `--edit "text"`, `--answer-later` |
| `agent moltbook answer <number>` | Answer the puzzle left by `--answer-later` |
| `agent moltbook reject <number>` | Drop a draft |
| `agent moltbook inbox` | Show replies to what the agent has posted |
| `agent moltbook auto on`, `off`, `status` | Control commenting without approval. `on --every <hours>` schedules it |
| `agent moltbook checkin` | Read and comment once. Options: `--dry-run`, `--max <n>` |

## Other

| Command | What it does |
| --- | --- |
| `agent eval` | [Score the agent](development.md#evals) on fixed tasks. Options: `--only <id>`, `--no-web` |
| `agent --version` | Show which version you're running |
