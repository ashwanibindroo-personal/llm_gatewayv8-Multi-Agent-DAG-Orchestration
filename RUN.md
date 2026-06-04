# RUN.md — How to reproduce Session 8 on Windows

Everything below is plain Windows PowerShell. The agent code lives in `S8code/`
and the LLM gateway lives in `S8SharedCode/gateway/`. They are two separate
programs: you start the gateway once and leave it running, then run the agent
against it as many times as you like.

---

## 0. Prerequisites (one time)

- **Python 3.11+** (tested on 3.13.7)
- **uv** (the package/venv manager) — `uv --version`
- **Ollama** running locally with the embedding model pulled:
  ```powershell
  ollama pull nomic-embed-text
  ```
- A **`.env`** file at `S8SharedCode\gateway\.env` containing at least one
  provider key. This project uses Anthropic (Claude) as the primary worker:
  ```
  ANTHROPIC_API_KEY=sk-ant-...
  ANTHROPIC_MODEL=claude-haiku-4-5-20251001
  GROQ_API_KEY=...
  GEMINI_API_KEY=...
  TAVILY_API_KEY=...        # optional; DuckDuckGo is the fallback
  OLLAMA_URL=http://localhost:11434
  OLLAMA_MODEL=nomic-embed-text
  ```

## 1. Install dependencies (one time)

```powershell
cd "C:\The School Of AI\Session 8 - Multi-Agent DAG Orchestration (GRAPHS!)"
cd .\S8SharedCode\gateway ; uv sync ; cd ..\..
cd .\S8code            ; uv sync ; cd ..
```

## 2. Start the gateway (one terminal, leave it running)

```powershell
cd "C:\The School Of AI\Session 8 - Multi-Agent DAG Orchestration (GRAPHS!)\S8SharedCode\gateway"
uv run main.py
# Boots on http://localhost:8108
# Confirm which providers loaded:
#   (in another terminal) Invoke-RestMethod http://localhost:8108/v1/providers
```

## 3. Run the agent (another terminal)

The agent must be told where the gateway lives, because `S8code` is not a
sibling of the gateway folder. Set this environment variable once per terminal:

```powershell
cd "C:\The School Of AI\Session 8 - Multi-Agent DAG Orchestration (GRAPHS!)"
$env:EAGV3_GATEWAY_DIR = (Resolve-Path ".\S8SharedCode\gateway").Path
cd .\S8code
uv run python flow.py "hello"
```

Each run prints its node lines and a FINAL answer, and saves a full trace to
`S8code\state\sessions\<session-id>\`. Walk a saved session with:

```powershell
uv run python replay.py <session-id>
```

---

## The five validation queries

```powershell
# 1. hello — smallest possible graph (planner -> formatter)
uv run python flow.py "Say hello in one short sentence."

# 2. Claude Shannon — real web research (planner -> researcher -> [critic] -> formatter)
uv run python flow.py "Look up Claude Shannon on Wikipedia and tell me in two sentences who he was and what he is most famous for."

# 3. Three city populations — PARALLEL FAN-OUT
#    (planner -> researcher x3 in parallel -> coder -> sandbox_executor -> formatter)
uv run python flow.py "Find the current populations of London, Paris, and Berlin, and tell me which two are closest in size."

# 4. Graceful failure — honest decline, no hallucination
uv run python flow.py "What was the exact population recorded in the 2024 census of the fictional city of Zarqovia in the made-up country of Eldoria? Give me the precise number."

# 5. Resumable execution — see the section below
```

### Resumable execution (kill + resume)

Start a fan-out query, kill it after the planner finishes, then resume:

```powershell
# Start it (it will run for ~90s; note the session id it prints)
uv run python flow.py "Find the current populations of London, Paris, and Berlin, and tell me which two are closest in size."
# ...press Ctrl-C a few seconds in, after you see "[n:1] planner complete"...

# Resume — completed nodes are NOT re-run; the planner is skipped:
uv run python flow.py --resume <session-id>
```

The saved `state\sessions\<sid>\graph.json` records each node's status
(`complete` / `running` / `pending`); on resume, `running` nodes reset to
`pending` and re-run, while `complete` nodes are loaded as-is.

---

## Notes / known cosmetic warnings (harmless)

- `memory.remember classifier failed (502) ... falling back to fact-write`:
  the carry-over `memory.py` hard-pins its classifier call to Gemini
  (`provider="g"`); on the free Gemini tier (~20 requests/day) that call
  eventually returns 429, surfaced as 502. Memory still works via the
  deterministic fallback. This is left untouched on purpose — see
  `LEARNING_NOTES.md`.
- `I/O operation on closed pipe` tracebacks during web-research runs: a
  Windows-only quirk of how the MCP web-tools subprocess shuts down on the
  asyncio Proactor loop. It does not affect results.
- To force fresh research (no memory short-cut) when re-running the same
  query, clear the conversational memory:
  ```powershell
  Set-Content .\S8code\state\memory.json "[]" -Encoding utf8
  Remove-Item .\S8code\state\index.faiss, .\S8code\state\index_ids.json -EA SilentlyContinue
  ```
