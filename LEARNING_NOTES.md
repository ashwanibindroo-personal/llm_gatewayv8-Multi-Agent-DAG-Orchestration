# Learning Notes — Session 8 (plain English)

These are the ideas that actually clicked while building this, written so a
future me (or a teammate) can pick them up fast.

---

## 1. The loop became a graph — that's the whole session

In Session 7 the agent ran a fixed loop: look, decide, act, remember, repeat.
One tool call per lap, and the entire history was re-sent to the model every
single lap. That is slow (you wait for each step in turn) and expensive (you
pay to re-read the same history over and over).

In Session 8 there is no `while` loop driving the model. Instead a **Planner**
reads the question and draws a small **graph** of work: each box is a skill,
each arrow means "this needs that one's output first." The runtime then runs
**every box whose inputs are ready at the same time**. Three independent
look-ups happen together instead of one after another.

The mental switch: *stop thinking "what is the next step" and start thinking
"what is the shape of the work."* Steps that don't depend on each other
shouldn't wait for each other.

## 2. The graph grows while it runs

The Planner doesn't have to draw the whole thing up front. The graph grows
from five places:
1. the Planner's first plan,
2. extra nodes a skill decides to add after it runs,
3. **fixed follow-on nodes declared in config** (this is how the Coder always
   gets a sandbox after it),
4. a **Critic** that gets slipped in automatically after certain skills,
5. a **recovery Planner** that gets added when a node fails.

So the graph is alive — it reshapes itself as work completes and as things go
wrong.

## 3. A "skill" is just two files, not a class

This surprised me most. Adding a brand-new skill (the **Verifier**) needed
**no Python at all** — only a block in `agent_config.yaml` and a prompt file
`verifier.md`. The engine loads skills generically; it never has a line of
code that says "Verifier." I proved it: after adding the Verifier, all 17
Python files in the agent were byte-for-byte identical to the original.

Lesson: when behaviour lives in *data* (config + prompts) instead of *code*,
you extend the system by adding data, and you can't accidentally break the
engine. This is the difference between a framework you configure and a program
you keep editing.

## 4. Don't ask a language model to do arithmetic — make it write code

Language models guess at numbers; they pattern-match digits instead of
calculating. The fix is the **Coder**: instead of answering "what's 17.5% of
2,840,000 + 98²", the model **writes a tiny Python program** and the system
**runs it**. The printed output is a real, executed result.

This even caught a subtle bug: the first version printed `506603` because the
model used floating-point math (`0.175 * 2840000 = 496999.99999999994`) and
then chopped off the decimal. Tightening the prompt to use exact arithmetic
gave the correct `506,604`. "Grounding" means *the computer did the sum, not
the model.*

## 5. Critic vs Verifier — two different jobs

- **Critic**: a gate. It runs automatically after certain skills, says
  pass/fail, and a *fail* makes the orchestrator throw away the blocked step
  and re-plan. It changes the graph.
- **Verifier** (the new skill): a second opinion. It judges a claim against
  the evidence and reports `holds / refuted / unsupported` with a confidence
  score, but it does **not** re-plan — it just annotates, and the formatter
  adds an honest caveat.

One enforces, one informs.

## 6. The funniest lesson: the Critic can't count either

I tested the recovery loop with "rewrite this to exactly 8 words." The Critic
kept rejecting drafts and the Planner kept re-planning — the loop worked
beautifully. But the answer it *finally accepted* was actually **ten** words.
The LLM Critic counted wrong.

That is the same weakness as §4: models are bad at exact, mechanical checks.
The right design is to have the Critic **count words with code** (via the
Coder/sandbox), exactly like we ground arithmetic. The recovery *machinery*
is solid; the *judgement* is only as good as whatever does the judging.

## 7. Parallel speedup has a hard ceiling (Amdahl's law)

Running three look-ups at once made a 184-second-of-work job finish in 77
seconds — a 2.38× speedup. But it can't go to 3×, because two things are
stuck running in order:
- the **serial tail** — planner, coder, formatter — always runs one after
  another (~17.5s), and
- the **slowest single branch** (~58s) sets the floor for the parallel part.

So even with infinite helpers the job can't finish faster than ~75s. The
speedup is bounded by *what can't be parallelised*. Adding more parallel
branches past that point buys nothing.

## 8. Hard-coded provider pins are fragile — config-driven routing isn't

The clearest real-world lesson came from a recurring `502` error. The cause:
the carry-over `memory.py` has `provider="g"` baked into its code — it always
calls Gemini. Gemini's free tier allows ~20 requests a day; once that ran out,
every memory call failed (and because the provider was *pinned*, there was no
fail-over).

Compare that to the skills, which route through `agent_routing.yaml`: a small
config file mapping each skill to a provider, with automatic fail-over. When
Gemini ran dry, I changed one config file to route through Claude and the
problem vanished — no code change. Same idea as §3: behaviour in data is
easier to change safely than behaviour in code. (I left `memory.py` alone on
purpose, as a living example of the anti-pattern.)

## 9. A wiring subtlety worth remembering

When I first wired the Coder, the final answer came back as raw JSON. The
reason: the Planner had attached the **formatter to the coder**, while the
**sandbox** (which holds the *executed* result) was a sibling — so the
formatter only ever saw the *source code*, never the output. The fix was to
make the chain strictly linear: `coder → sandbox → formatter`, so the
formatter reads the result the sandbox produced. Lesson: in a graph, *what a
node can see is exactly what it's wired to* — draw the arrows deliberately.

## 10. Resilience is cheap if you write state atomically

The agent saves the graph to disk after every step, writing to a temp file and
then renaming it (rename is atomic). So if the process is killed mid-write,
the last good snapshot survives. On resume, finished nodes are loaded as-is
(never repeated) and only the interrupted ones re-run. I verified this by
killing a run after the planner finished and resuming — the planner was not
re-run.

---

### One-line summary
Session 8 is about moving *control flow* out of a Python loop and into a
**graph the agent builds for itself** — which unlocks parallelism, makes
skills addable as data, and makes both grounding (run real code) and
resilience (atomic state) natural parts of the design.
