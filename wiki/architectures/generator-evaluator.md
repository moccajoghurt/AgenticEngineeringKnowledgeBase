---
type: architecture
name: Generator–Evaluator Split
aliases: [Planner-Generator-Evaluator, Sprint Contract, Generator/Evaluator Separation]
status: established
first_seen: 2026-03
tags: [harness, evaluation, long-running, multi-agent, verification]
sources:
  - [[sources/deep-research-agentic-se-2026]]
---

# Generator–Evaluator Split

## One-liner
Separate the agent that *produces* work from the agent that *judges* it. In the full form: a **planner**, a **generator**, and an **evaluator**, where generator and evaluator agree a contract before code is written and the evaluator validates against real behavior before passing or failing.

## How it works
From Anthropic's March 2026 harness-engineering post, long-running autonomous coding improved when the system:

1. **Decomposed work into chunks** small enough to complete and validate.
2. **Handed off context cleanly** between sessions, or managed it via compaction (see [[context-compaction]]).
3. **Separated the generator from the evaluator** so the producer isn't also the judge.

In the full-stack version:

- **Planner** decomposes the goal.
- **Generator** and **evaluator** negotiate a **"sprint contract"** — what will be built and how it will be judged — *before* code is written.
- **Evaluator** uses Playwright-based testing to validate UI, API, and database behavior, then passes or fails the sprint.

```
plan ──► sprint contract ──► generate ──► evaluate (Playwright: UI/API/DB)
              ▲                                  │
              └──────── fail: renegotiate ◄──────┘
```

OpenAI's Feb 2026 harness post reaches a parallel conclusion: most engineer effort goes into designing environments, building feedback loops, making the app + observability legible to the agent, versioning plans/knowledge in the repo, and running recurring background cleanup to prevent drift.

## The evaluator-cost boundary
The most important practical finding: **the evaluator is not always worth its cost.**

- **Worth it** when the task is *beyond what the model can do reliably solo* — search-heavy, uncertain, long-horizon.
- **Wasteful overhead** when the task is *bounded and already legible* to the model — the evaluator adds latency and tokens for no quality gain.

This is the crux of the "agent loop vs. spec file" decision (see [[2026-agentic-engineering-operating-model]]): reach for the full generator/evaluator loop only when the problem is a genuine search problem with a trustworthy eval harness, strict stopping criteria, budget limits, and rollback boundaries.

## Relationship to verification
This is the **structural** form of [[verification-feedback-loop]]: where the verification principle says "give the agent a way to check its work," the generator/evaluator split says "make the checker a separate agent with its own contract, so the producer can't grade its own homework." The sprint contract is a lightweight, per-chunk [[spec-driven-development|spec]].

## When to use
- Long-running or unattended runs (see [[scheduled-agents]], [[ralph-loop]]) where no human is in the loop to catch drift.
- Tasks at or beyond the model's reliable solo boundary.

## When *not* to use
- Bounded, solo-reliable tasks — a single deterministic verification pass is cheaper and sufficient.

## Related
- [[verification-feedback-loop]] — the principle this architecture instantiates.
- [[spec-driven-development]] — the sprint contract as a negotiated spec.
- [[ralph-loop]] — completion-condition loops; the evaluator can be the loop-exit gate.
- [[2026-agentic-engineering-operating-model]] — quality-control layer of the stack.

## Sources
- [[sources/deep-research-agentic-se-2026]] — Anthropic (Mar 2026) and OpenAI (Feb 2026) harness-engineering posts.
