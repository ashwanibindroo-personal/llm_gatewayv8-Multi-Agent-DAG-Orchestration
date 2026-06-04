# EAG V3 — Session 8: Multi-Agent DAG Orchestration

📺 **Demo video:** https://youtu.be/6jIm7jYfbCQ

This session turns the Session 7 agent — a strict serial loop — into a
**growing directed-acyclic-graph (DAG) orchestrator**. The graph *is* the
agent loop: every node is a typed skill, edges carry the upstream result,
and the runtime executes all ready nodes **in parallel**. Independent
sub-tasks (e.g. "find the population of London / Paris / Berlin") run at the
same time instead of one after another.

Every claim in this README is backed by a captured log in [`traces/`](traces).

---

## 1. The big idea, in one picture

**Session 7 (old):** one loop, one tool call per lap, full history re-sent every lap.

```
Perception → Decision → Action → Memory →  (repeat 11×)
```

**Session 8 (new):** the Planner emits a small graph of skill nodes; the
Executor runs every node whose inputs are ready, in parallel; the graph
*grows* at runtime.

```
                 ┌─ researcher (London) ─┐
   planner  ─────┼─ researcher (Paris)  ─┼─→ coder → sandbox → formatter
                 └─ researcher (Berlin) ─┘
                  (these three run AT THE SAME TIME)
```

The graph grows from five sources (see `S8code/flow.py`): the Planner's seed
plan, dynamic successors a skill emits, **static `internal_successors`** from
the YAML (this is how Coder → SandboxExecutor auto-chains), **Critic
auto-insertion** on edges out of `critic:true` skills, and **Planner
recovery** when a node fails.

A "skill" is just **two files** — a block in `agent_config.yaml` and a prompt
`.md`. There is no Python class per skill. That is *why* you can add a whole
new capability without touching the engine (Requirement #5).

---

## 2. What was built this session

| # | Requirement | Where | Evidence |
|---|---|---|---|
| 1 | Pass the 5 validation traces | `S8code/` | [`traces/01`–`05`](traces) |
| 2 | Prove parallel fan-out speedup on a custom query | `prompts/planner.md` | [§6](#6-requirement-2--parallel-fan-out-speedup), `traces/07` |
| 3 | Critic pass/fail splice + Planner recovery | `prompts/`, `agent_config.yaml` | [§7](#7-requirement-3--critic-splice--planner-recovery), `traces/02,06` |
| 4 | Flesh out the Coder prompt (sandbox execution) | `prompts/coder.md` | [§8](#8-requirement-4--the-coder-grounds-computation) |
| 5 | Add a new skill via YAML only (no engine edits) | `prompts/verifier.md` + YAML | [§9](#9-requirement-5--a-brand-new-skill-the-verifier) |
| 6 | Video + log-verified README | [demo video](https://youtu.be/6jIm7jYfbCQ), this file, `YOUTUBE_SCRIPT.md` | `traces/` |

Plus an infrastructure addition requested for this session: **Anthropic
(Claude) was added to the Gateway** as a worker provider ([§5](#5-gateway-v8--anthropic-added)).

---

## 3. Layout

```
Session 8/
├── README.md                ← you are here (log-verified)
├── RUN.md                   ← exact reproduction commands (Windows)
├── LEARNING_NOTES.md        ← what changed vs S7, in plain English
├── YOUTUBE_SCRIPT.md        ← demo walkthrough
├── traces/                  ← captured logs + full session folders
│   ├── 01_hello.log … 07_speedup_custom.log
│   └── sessions/<demo>__<sid>/   (graph.json + per-node JSON)
├── S8code/                  ← the agent (our working copy; engine untouched)
└── S8SharedCode/
    └── gateway/             ← LLM Gateway V8 (+ Anthropic), runs on :8108
```

The course scaffold is `S8SharedCode/`. We copied `S8SharedCode/code` →
`S8code/` and did all agent work there, leaving the scaffold pristine as a
reference and as the "before" picture for the engine-untouched proof.

---

## 4. The skill catalogue

| skill | role | tools | routed to |
|---|---|---|---|
| planner | decompose query into graph nodes; re-plan on failure | – | anthropic |
| researcher | multi-step web research | web_search, fetch_url | anthropic |
| retriever | search the indexed knowledge base | search_knowledge | anthropic |
| distiller | extract structured fields (`critic:true`) | – | anthropic |
| summariser | condense / draft text | – | anthropic |
| critic | pass/fail evaluation of an upstream node | – | groq |
| **verifier** | **NEW — check a claim against evidence (confidence)** | – | anthropic |
| coder | write Python for exact computation | – | anthropic |
| sandbox_executor | run the Coder's Python in a subprocess | – | (bypasses LLM) |
| formatter | render the final answer (terminal) | – | anthropic |

---

## 5. Gateway V8 + Anthropic added

Gateway V8 (port 8108) adds per-skill tagging, a cost-by-agent endpoint,
direct routing (`agent_routing.yaml`), and built-in 5xx retries.

We added **Anthropic (Claude)** as a worker provider. Anthropic's Messages
API is not OpenAI-compatible, so it needs its own adapter. The adapter was
ported from the Session 7 gateway and registered in seven places:
`AnthropicProvider` + `_anthropic_clean_schema` and `build_providers` and the
capability override (`providers.py`); `LIMITS` + `SHORTCUTS` (`router.py`);
`DEFAULT_ORDER` + `TIER_TO_ORDER` (`main.py`). Confirmed live:

```
> Invoke-RestMethod http://localhost:8108/v1/providers
providers : {anthropic, gemini, groq}
models    : {anthropic=claude-haiku-4-5-20251001, gemini=gemini-2.5-flash, groq=openai/gpt-oss-120b}

> POST /v1/chat {provider:"anthropic", "Reply with one word: pong"}
provider used: anthropic ; model: claude-haiku-4-5-20251001 ; text: pong
```

`agent_routing.yaml` pins the cognitive skills to Anthropic and keeps the
Critic on Groq, so a single run visibly spreads work across **two**
providers — the direct-routing feature in action.

---

## 6. Requirement 1 — the five validation traces

(Logs: `traces/01_hello.log` … `traces/05_resume_part2.log`. Noise lines
filtered for readability; full logs and session folders are in `traces/`.)

**1. hello** — smallest possible graph.
```
[n:1] planner    complete (4.3s)
[n:2] formatter  complete (4.0s)
FINAL: Hello! How can I help you today?
```

**2. Claude Shannon** — real web research; the Planner also inserted a Critic
to police the "two sentences" constraint, and it **passed**.
```
[n:1] planner     complete (7.9s)
[n:2] researcher  complete (55.7s)
[n:3] critic      complete (8.8s)      ← critic PASS splice
[n:4] formatter   complete (7.1s)
FINAL: Claude Elwood Shannon (1916–2001) was an American mathematician …
       most famous for his 1948 paper "A Mathematical Theory of Communication" …
```

**3. Three city populations** — the parallel fan-out, 7 nodes.
```
[n:1] planner           complete (5.3s)
[n:2] researcher        complete (65.2s)   ┐
[n:3] researcher        complete (54.2s)   ├ run concurrently
[n:4] researcher        complete (64.6s)   ┘
[n:5] coder             complete (8.2s)
[n:6] sandbox_executor  complete (0.3s)
[n:7] formatter         complete (6.0s)
FINAL: London 9.1M, Paris 2.04M, Berlin 3.77M — Paris and Berlin are
       closest, 1.73 million apart.
```

**4. Graceful failure** — a fictional place; the agent declines honestly
instead of inventing a number.
```
[n:1] planner    complete (4.6s)
[n:2] formatter  complete (4.1s)
FINAL: I cannot provide the requested data because Zarqovia and Eldoria are
       fictional places that do not exist in reality. …
```

**5. Resumable execution** — killed mid-run, then resumed.
At the kill, `state/sessions/<sid>/graph.json` held:
```
n:1 planner     complete
n:2 researcher  running
n:3 researcher  running
n:4 researcher  running
n:5 coder       pending
```
On resume, the node lines **start at n:2** — the completed planner is **not
re-run**; the in-flight researchers re-run and the graph finishes:
```
[n:2] researcher        complete (44.3s)   ← resumes here; n:1 planner is NOT repeated
[n:3] researcher        complete (36.6s)
[n:4] researcher        complete (40.3s)
[n:5] coder             complete (6.4s)
[n:6] sandbox_executor  complete (0.1s)
[n:7] formatter         complete (3.9s)
FINAL: … Paris and Berlin are the two closest in size, 1.71 million apart.
```
Persistence uses atomic writes (temp file + rename), so a kill mid-write
cannot corrupt the last snapshot.

---

## 7. Requirement 2 — parallel fan-out speedup

Custom query (not one of the five defaults): *"Find the heights of the Eiffel
Tower, the Statue of Liberty, and Big Ben, and tell me which two are closest
in height."* (`traces/07_speedup_custom.log`).

The saved per-node timestamps **prove** the researchers ran concurrently —
their time intervals overlap:

| node | starts at | ends at | duration |
|---|---|---|---|
| planner | 0.0s | 7.1s | 7.1s |
| researcher | 9.1s | 66.9s | 57.8s |
| researcher | 10.8s | 66.9s | 56.1s |
| researcher | 13.9s | 66.9s | 53.0s |
| coder | 66.9s | 72.9s | 5.9s |
| sandbox_executor | 72.9s | 73.0s | 0.1s |
| formatter | 73.0s | 77.4s | 4.4s |

```
wall-clock (first start → last end)      :  77.4 s
sum of all node durations (serial-equiv) : 184.5 s
speedup                                  :  2.38×
time saved by parallelism                : 109.1 s   (researchers: sum 166.9s, max 57.8s)
FINAL: Statue of Liberty (46.05 m) and Big Ben (96 m) are closest, 49.95 m apart.
```

**The bound (Amdahl's law).** The serial tail — planner + coder + sandbox +
formatter = **17.5s** — must run sequentially no matter what. Add the
*slowest* single researcher (57.8s) and the wall-clock can never drop below
~**75.3s**, so the speedup is capped at ~184.5 / 75.3 ≈ **2.45×**. We measured
**2.38×** — right at the ceiling. More parallel branches cannot beat the
serial overhead plus the slowest branch.

---

## 8. Requirement 3 — Critic splice + Planner recovery

**Pass splice** is shown in the Shannon trace above (`researcher → critic
(pass) → formatter`).

**Fail → recovery** (`traces/06_critic_recovery.log`): *"Rewrite this
sentence so it is EXACTLY eight words long."* The draft writer feeds a Critic
that checks the constraint; on failure the orchestrator skips the blocked
child and splices in a recovery Planner. The loop fired repeatedly:
```
[n:2] summariser  complete   →  [n:3] critic complete
  ↪ critic-fail recovery: planner node n:5 for n:2
[n:5] planner     complete   →  [n:6] formatter → [n:7] critic
  ↪ critic-fail recovery: planner node n:9 for n:6
…  (the splice + recovery loop repeats) …
[n:38] critic     complete   ← finally PASSES, no recovery
[n:39] formatter  complete
FINAL: The Eiffel Tower is a famous iron tower in Paris.
```

**Honest teaching point:** that final sentence is actually *ten* words, yet
the LLM-based Critic eventually accepted it — **language models cannot count
reliably**. This is the very same weakness the Coder fixes for arithmetic
(§9). A production word-count Critic should ground its check in the Coder /
sandbox, exactly as we ground math. The recovery *mechanism* works perfectly;
the *judgement* is only as good as the model doing it.

Failure classification (`S8code/recovery.py`) keeps recovery sane: `transient`
gateway errors are skipped (the gateway already retried), `validation_error`
(bad JSON) is skipped (it's a prompt bug), and only genuine `upstream_failure`
triggers a re-plan.

---

## 9. Requirement 4 — the Coder grounds computation

Language models are unreliable at exact arithmetic, so the Coder **writes a
Python program** that the sandbox **runs**; the printed output is the
grounded answer. The catalogue chains it automatically:
`coder → sandbox_executor → formatter`, so the formatter reports the
*executed* result, not the source code.

```
> uv run python flow.py "Compute the exact value of 17.5 percent of 2,840,000 plus 98 squared …"
[n:1] planner           complete (5.4s)
[n:2] coder             complete (7.4s)
[n:3] sandbox_executor  complete (0.2s)
[n:4] formatter         complete (5.2s)
FINAL: 17.5 percent of 2,840,000 is 497,000. 98 squared is 9,604.
       The sum of these two values is 506,604.
```

(The prompt explicitly warns against binary-float truncation — an earlier
draft printed `506603` from `496999.99999999994`; the fixed prompt yields the
exact `506,604`.) The sandbox is a **usability** boundary (wall-clock and
output caps, scrubbed environment), not a security sandbox.

---

## 10. Requirement 5 — a brand-new skill: the Verifier

The Verifier is an independent second opinion: given a claim and the evidence
behind it, it returns `holds` / `refuted` / `unsupported` with a confidence
score. Unlike the Critic, it does **not** trigger re-planning — it annotates
the answer.

```
> uv run python flow.py "Evidence: 'In 2023 the company's revenue grew 12 percent
   and it opened three new offices.' Claim: the company became profitable in 2023.
   Does this claim hold?"
[n:1] planner    complete (6.8s)
[n:2] verifier   complete (3.9s)
[n:3] formatter  complete (4.8s)
FINAL: The claim … is unsupported by the evidence. … Revenue growth alone does
       not establish that a company became profitable.
```

**Proof it needed zero engine changes.** Adding the Verifier touched only
`prompts/verifier.md` and an entry in `agent_config.yaml` (plus prompt
guidance for the Planner/Formatter). Every Python file in `S8code` is
**byte-for-byte identical** to the pristine scaffold:

```
> SHA-256 compare S8code\*.py  vs  S8SharedCode\code\*.py
project .py CHANGED vs pristine : (NONE)
project .py IDENTICAL (17) : action, artifacts, decision, flow, gateway,
   mcp_runner, mcp_server, memory, perception, persistence, recovery, replay,
   sandbox, schemas, skills, vector_index, tests\test_recovery
```

The orchestrator never learned the Verifier exists in code — it loaded it
generically from the catalogue. That is the whole point of a data-driven
skill registry.

---

## 11. Running it

See [`RUN.md`](RUN.md). In short: start the gateway from
`S8SharedCode/gateway` (`uv run main.py`), then from `S8code` set
`$env:EAGV3_GATEWAY_DIR` to the gateway path and `uv run python flow.py "<query>"`.

---

## 12. Known cosmetic warnings (harmless)

- **`memory.remember classifier failed (502) … falling back to fact-write`** —
  the carry-over `memory.py` hard-pins its classifier to Gemini
  (`provider="g"`); Gemini's free tier (~20 req/day) returns 429, surfaced as
  502. Memory still works via the deterministic fallback. Left untouched on
  purpose — it is a textbook case for *why* configurable routing
  (`agent_routing.yaml`) beats a hard-coded pin. See `LEARNING_NOTES.md`.
- **`I/O operation on closed pipe`** tracebacks during web research — a
  Windows-only artifact of the MCP subprocess shutting down on the asyncio
  Proactor loop. Does not affect results.
