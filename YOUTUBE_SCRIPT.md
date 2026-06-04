# YouTube Demo Script — Session 8: Multi-Agent DAG Orchestration

Target length: **8–10 minutes**. Two terminals visible: **left = gateway**,
**right = agent**. Each scene lists what to *show* and what to *say*.

Tip before recording: have the gateway already running, and clear memory once
so the populations demo fans out:
```powershell
Set-Content .\S8code\state\memory.json "[]" -Encoding utf8
Remove-Item .\S8code\state\index.faiss, .\S8code\state\index_ids.json -EA SilentlyContinue
```

---

## Scene 0 — Hook (0:00–0:45)

**Show:** the title, then the two diagrams from README §1 (serial loop vs graph).

**Say:** "In Session 7 my agent ran a strict loop — one tool call per lap,
re-sending the whole history every time. In Session 8 I replaced that loop
with a *graph the agent builds for itself*. Independent work now runs in
parallel. I'll show five validation runs, prove the parallel speedup and its
limit, demonstrate a self-correcting critic loop, ground arithmetic in real
code execution, and add a brand-new skill without touching the engine."

## Scene 1 — The gateway, with Claude added (0:45–1:45)

**Show (left terminal):** `uv run main.py` already up. Then run:
```powershell
Invoke-RestMethod http://localhost:8108/v1/providers
```
**Say:** "The Gateway V8 runs on port 8108. I added Anthropic's Claude as a
worker provider — here it is, alongside Gemini and Groq. A quick `/v1/chat`
with `provider:anthropic` returns 'pong', so it's live. Each skill is routed
to a provider through a config file, `agent_routing.yaml` — the cognitive
skills go to Claude, the critic goes to Groq, so one run uses two providers."

## Scene 2 — hello (the smallest graph) (1:45–2:15)

**Show (right):** `uv run python flow.py "Say hello in one short sentence."`
**Say:** "Smallest possible graph: the Planner makes two nodes — itself and a
formatter — and we get a greeting. Two nodes, done."

## Scene 3 — Claude Shannon + a Critic that PASSES (2:15–3:15)

**Show:** the Shannon command; point at the node lines as they appear.
**Say:** "Now real web research. Planner, then a researcher that actually
searches the web, then — notice this — the Planner inserted a *Critic* to
check my 'two sentences' constraint. The critic passes, the formatter writes
the answer. That's the critic *pass* splice."

## Scene 4 — Parallel fan-out (the headline) (3:15–4:45)

**Show:** the populations command. Let the three researchers appear.
```powershell
uv run python flow.py "Find the current populations of London, Paris, and Berlin, and tell me which two are closest in size."
```
**Say:** "Three cities, three independent look-ups. Watch the graph: the
Planner fans out to three researchers that run **at the same time**, then a
Coder compares the numbers, runs in the sandbox, and the formatter answers.
Seven nodes. The three researchers each took ~60 seconds, but because they
ran together, the whole thing finished in about 85 — not 180."

## Scene 5 — Proving the speedup and its ceiling (4:45–6:00)

**Show:** README §7 table (the timestamps), or `replay.py` on the speedup
session.
**Say:** "Here's the proof from the saved timestamps on a custom query —
three landmark heights. The three researchers' time windows overlap: they
genuinely ran in parallel. Wall-clock 77 seconds; the same work done one-at-a
time would be 184. That's a 2.4× speedup. But it can't reach 3×: the planner,
coder and formatter still run in order — that's about 17 seconds you can never
parallelise — plus you're always stuck waiting for the slowest single branch.
That floor is Amdahl's law, and we're sitting right on it."

## Scene 6 — Grounding arithmetic in code (6:00–7:00)

**Show:**
```powershell
uv run python flow.py "Compute the exact value of 17.5 percent of 2,840,000 plus 98 squared, and tell me the single final number."
```
**Say:** "Language models are bad at exact math. So instead of *answering*,
the Coder *writes a Python program*, the sandbox *runs* it, and the formatter
reports what actually executed: 506,604. The number is grounded in a real
computation, not a guess. The chain coder → sandbox → formatter is automatic —
the Planner just asks for a coder."

## Scene 7 — Critic FAILS → Planner recovers (7:00–8:00)

**Show:** the 8-word rewrite command; point at the repeated
`↪ critic-fail recovery: planner node …` lines.
**Say:** "Now the self-correcting loop. I ask for a rewrite of *exactly eight
words*. The critic checks it, fails it, and the orchestrator splices in a
recovery Planner to try again — you can see it loop. And here's an honest
finding: the answer it finally accepted is actually ten words. The LLM critic
miscounted — the same weakness as arithmetic. The recovery *mechanism* is
perfect; it just shows that exact checks should be grounded in code too."

## Scene 8 — A brand-new skill, zero engine edits (8:00–9:00)

**Show:** the verifier command, then the SHA-256 comparison from README §10.
```powershell
uv run python flow.py "Evidence: 'In 2023 the company's revenue grew 12 percent and it opened three new offices.' Claim: the company became profitable in 2023. Does this claim hold?"
```
**Say:** "Finally, I added a completely new skill — a Verifier — that checks a
claim against evidence. It correctly says 'unsupported': revenue growth
doesn't prove profitability. And here's the punchline: I added it with only a
config entry and a prompt file. Every Python file in the engine is byte-for-
byte identical to the original. The orchestrator never learned the Verifier
exists in code — it loaded it from data."

## Scene 9 — Resumability + wrap (9:00–10:00)

**Show:** kill a run after `[n:1] planner complete`, then
`uv run python flow.py --resume <sid>`; point out it restarts at n:2.
**Say:** "And it's crash-safe: I kill a run mid-flight, resume it, and the
completed planner is not repeated — only the interrupted work re-runs, because
state is written to disk atomically after every step. So: a loop became a
self-building graph — parallel, groundable, extensible as data, and
resumable. That's Session 8."

---

### Shot list / b-roll
- `traces/` folder open in the file explorer (proof the runs are real).
- `agent_config.yaml` showing the `verifier` block.
- `git diff`/hash output showing the engine files unchanged.
- The README speedup table on screen during Scene 5.
