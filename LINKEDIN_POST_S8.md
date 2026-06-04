# LinkedIn Post — Session 8

---

🧠➡️🕸️ I just rebuilt my AI agent's "brain" — from a single loop into a graph it
draws for itself.

In my last build, the agent ran a strict loop: look → decide → act → remember,
one tool call at a time, re-sending its entire history every lap. Correct, but
slow and token-hungry.

In Session 8 of the EAG V3 course, the loop is gone. Now a **Planner** reads
your question and builds a small **graph of skills**, and the runtime executes
every independent step **in parallel**.

What that unlocked, measured on real runs:

⚡ **2.4× faster** on a fan-out query — three web look-ups that used to run
back-to-back (184s of work) now overlap and finish in 77s. And I learned its
limit the hard way: Amdahl's law caps the speedup at ~2.45×, because the
planner/coder/formatter tail still runs in order. You can't parallelise the
parts that depend on each other.

🧮 **Arithmetic you can trust.** Language models guess at numbers. So my "Coder"
skill *writes a Python program* and a sandbox *runs it*. The answer is executed,
not hallucinated.

🔁 **Self-correction.** A Critic checks a step; if it fails, the orchestrator
splices in a recovery Planner and tries again — automatically.

🧩 **Extensible as data, not code.** I added a brand-new "Verifier" skill using
only a config entry and a prompt file — *zero* changes to the engine. Proof:
all 17 engine files stayed byte-for-byte identical.

🤔 My favourite lesson: I asked the agent to "rewrite this in exactly 8 words."
The recovery loop fired perfectly… and then the Critic happily accepted a
10-word answer. Turns out LLMs can't count any better than they can do math —
which is exactly why mechanical checks belong in executed code, not in a
model's head.

The shift in mindset: stop asking "what's the next step?" and start asking
"what's the *shape* of the work?" Steps that don't depend on each other
shouldn't wait for each other.

#AI #Agents #LLM #SoftwareEngineering #EAGV3 #Anthropic #Claude
