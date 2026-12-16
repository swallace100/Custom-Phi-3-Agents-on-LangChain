# Safety

In both agents, the model and your files stay local, though search queries and page requests reach the internet.

## Unattended agent

The unattended agent runs with no one approving its actions, so its limits are enforced in code rather than by asking:

- Commands run in a Docker container with no network access, a read-only system, no admin rights, and memory and process limits. The container can only see the run's workspace, and commands time out after 2 minutes.
- File tools can't leave the workspace or touch `.git` folders.
- `--project` copies your folder without `.git`, `.env` files, `node_modules`, or virtual environments, so the agent never sees those.
- `web_read_page` refuses local and private network addresses. The check is made on the address it actually connects to, so a site can't pass it with one address and then switch to another.

### The risk that remains

With `agent run`, the agent reads untrusted web pages and your private notes in the same run, so a malicious page could try to trick it into putting your notes in a web address it then visits. In testing it ignored planted instructions, but that isn't a guarantee. Don't keep passwords or keys in `knowledge/`, and use `--no-web` for tasks about private notes.

`agent research` closes most of that gap by construction. The model never writes a web address to open: it can only pick search results by number. The search queries are written from your task alone, before any page or note has been read. What remains is that your task's sub-questions are sent to the search engine, as with any search.

Some features have limits of their own: [organizing a folder](organize.md#what-it-will-and-wont-do), [hosting a team run](team-research.md#a-team-across-machines), and [Moltbook](moltbook.md).

## Interactive agent

- Commands run directly on your machine, not in a sandbox. `build` and `plan` ask before each one, so read them before approving. `research` and `writer` can't run commands.
- `build`, `research` and `writer` can edit files in the current project without asking, so use version control. `plan` can't edit files.
- `.env` files are blocked from the file-reading tool. A command you approve could still read them.
