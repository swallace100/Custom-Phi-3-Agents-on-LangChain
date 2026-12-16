# Organizing a folder

The commands on this page use the `agent` shortcut from [Get started](../README.md#3-run-your-first-task). Without it, type `.venv\Scripts\agent` from the project folder instead.

`agent organize` sorts the loose files in a real folder into subfolders. It works in two stages, and only the second one moves anything.

```powershell
agent organize C:\Users\me\Downloads
agent organize C:\Users\me\Downloads "Put invoices in Invoices and photos in Photos"
agent apply <run id>
agent undo <run id>
```

1. **Plan:** code lists the files. The model proposes a few subfolders, then says which one each file belongs in. The plan is saved as `report.md` to read and `moves.json` to apply. The folder is not touched.
2. **Apply:** `agent apply` makes the moves. `agent undo` puts every file back and removes the folders it made.

You can edit `moves.json` before applying it. If you leave out the instruction, the agent sorts files by what they are.

## What it will and won't do

- It only moves files. Nothing here can delete, rename, overwrite or edit a file.
- It only moves files that sit directly in the folder. Existing subfolders and their contents are left alone, though the agent can move files into them.
- It skips files whose names start with a dot, symbolic links, and any file that changed after the plan was made.
- If a file with the same name is already in the destination, the file stays where it is.
- It refuses a whole drive, your home folder, and code repositories.
- It reads file names, sizes, dates, and the first line of text files. Everything stays on your machine: this command has no web access.

Sixty files take about 30 seconds to plan. Expect a few debatable choices, such as a manual filed under work documents, so read the plan first.
