# Your notes

The commands on this page use the `agent` shortcut from [Get started](../README.md#3-run-your-first-task). Without it, type `.venv\Scripts\agent` from the project folder instead.

Put notes and documents in `knowledge/`, then index them:

```powershell
agent index
agent research "Summarize my notes on Heron" --no-web
```

Run `agent index` again whenever you add or change files. It only re-processes the ones that changed. Git ignores everything you put in `knowledge/`, so your notes won't end up in a commit.

Don't keep passwords or keys there. See [Safety](safety.md).

## Supported files

- PDF. Answers name the page.
- Word documents (`.docx`). Save older `.doc` files as `.docx` first.
- Text: `.md`, `.txt`, `.rst`, `.html`, `.csv`, `.json`, `.yaml`, `.yml`, `.toml`
- Code: `.py`, `.js`, `.ts`

`agent index` lists any PDF or Word file it had to skip and why. The usual reasons are a scanned PDF, which holds pictures of pages with no text in them, and a password-protected PDF. Files of other types are ignored without a message.

## How search works

Search works two ways at once. It finds text that means the same as your question, and it finds exact words such as part numbers, names and codes, which meaning-based search tends to miss among similar entries.

To see what the agent would find, search directly:

```powershell
agent search "heron deployment"
```
