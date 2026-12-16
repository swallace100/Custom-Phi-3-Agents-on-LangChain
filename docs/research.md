# Research

The commands on this page use the `agent` shortcut from [Get started](../README.md#3-run-your-first-task). Without it, type `.venv\Scripts\agent` from the project folder instead.

`agent research` answers a question from the web and [your notes](notes.md), and writes a report that cites its sources.

```powershell
agent research "Compare SQLite and DuckDB for local analytics"
agent research "Summarize my notes on Heron" --no-web
```

The report is saved as `report.md` in the run's folder. It ends with an Evidence section that lists each checked quote under its source, so you can verify a claim without rereading the page. A checked quote shows that the source says it. It doesn't show that the source is right.

A question with four parts takes about 2 to 4 minutes. For a second opinion on an answer, use [team research](team-research.md).

## What earlier research found

Every `agent research` and `agent team` run that uses the web saves its checked notes, each with the page it came from. Later runs start from them:

- When a new question is close to one answered before, the agent reads those same pages again first. If they answer it, no web search is made.
- A remembered note is never used as evidence. It only says where to look, and the page is read and its quotes checked afresh, so an out-of-date note can't end up in a report.
- These notes are kept apart from your own files in `knowledge/`. They began as text on web pages, so they are trusted less.

```powershell
agent recall "who created Rust"
agent research "..." --no-memory
```

`agent recall` shows what has been remembered: the fact, its quote, the page, and when it was found. `--no-memory` runs without using or adding to it.

In one test, a second question about a topic researched earlier made no searches at all. That also keeps you under the search engines' limits.

## How research works

`agent research` doesn't let the model steer. Code runs the steps, and the model does one small job at a time, each in a fresh conversation:

```
split -> gather (once per sub-question) -> write <-> review
```

1. **Split:** the model breaks the task into at most 5 sub-questions, each asking for one thing.
2. **Gather:** for each sub-question, code searches your notes and the web. The model picks which results to read by number. For each page, the model lists facts with a quote for each one, and code keeps a fact only if its quote appears word for word in the page.
3. **Write:** the model writes the report from the kept notes only. It never sees whole pages at this point.
4. **Review:** code checks that every URL cited is one the notes came from. Then the model checks the report against the notes.

## Search limits

Search engines block a client that asks too often, usually for under an hour. Four engines are used so that one being blocked doesn't matter. If all of them refuse, the report says how many searches failed instead of claiming there was no evidence. Many research runs in a row are the usual cause, so space out large batches.

To stay under those limits, the agent waits at least 2 seconds between searches. Set `AGENT_SEARCH_PAUSE_SECONDS` to change that.
