# Customizing

| To change                              | Edit                                                                                                                     |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Unattended agent: prompts and workflow | [agent/graph.py](../agent/graph.py)                                                                                         |
| Research runs: prompts and workflow    | [agent/research.py](../agent/research.py)                                                                                   |
| Team runs: the board and the agents    | [agent/team.py](../agent/team.py)                                                                                           |
| The queue, and what research remembers | [agent/jobs.py](../agent/jobs.py), [agent/memory.py](../agent/memory.py)                                                       |
| Organize runs: prompts and rules       | [agent/organize.py](../agent/organize.py)                                                                                   |
| Unattended agent: limits               | [agent/config.py](../agent/config.py)                                                   |
| Interactive agent: permissions         | [opencode.jsonc](../opencode.jsonc)                                                                                         |
| Interactive agent: modes               | [.opencode/agents/](../.opencode/agents/)                                                                                   |
| Model or context size                  | [ollama/Modelfile](../ollama/Modelfile), then `limit.context` in `opencode.jsonc` and `context_tokens` in `agent/config.py` |
| Web tools                              | [tools/web-search/](../tools/web-search/) (`npm test` runs its tests)                                                       |
| Search engine settings                 | [searxng/settings.yml](../searxng/settings.yml)                                                                             |

Run the setup script afterwards so the interactive agent picks up your changes in other folders too.

## Environment variables

These override the defaults in [agent/config.py](../agent/config.py) without editing it:

| Variable | Default | What it sets |
| --- | --- | --- |
| `AGENT_MODEL` | `agent` | The Ollama model to use |
| `AGENT_EMBEDDING_MODEL` | `nomic-embed-text` | The model that indexes your notes |
| `AGENT_OLLAMA_URL` | `http://127.0.0.1:11434` | Where Ollama is running |
| `AGENT_SEARXNG_URL` | `http://127.0.0.1:8888` | Where SearXNG is running |
| `AGENT_SANDBOX_IMAGE` | `python:3.13-slim` | The Docker image commands run in |
| `AGENT_KNOWLEDGE_DIR` | `knowledge` | Your notes |
| `AGENT_RUNS_DIR` | `runs` | Where runs are saved |
| `AGENT_DATA_DIR` | `.data` | Indexes, the queue and saved progress |
| `AGENT_SEARCH_PAUSE_SECONDS` | `2` | The shortest wait between web searches |

## Context size

A larger context fits more but runs slower, because more of the model spills from the GPU onto the CPU:

| `num_ctx`     | CPU/GPU split | Speed       |
| ------------- | ------------- | ----------- |
| 8K            | 12% / 88%     | 35 tokens/s |
| 16K           | 16% / 84%     | 30 tokens/s |
| 24K           | 21% / 79%     | 26 tokens/s |
| 32K (current) | 24% / 76%     | 23 tokens/s |
