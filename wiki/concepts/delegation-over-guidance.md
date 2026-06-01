---
type: concept
name: Delegation over Guidance
aliases: [Full-Context Briefs, Walk-Away Workflow]
status: emerging
first_seen: 2026-04
tags: [prompting, workflow, opus-4-7]
sources:
  - [[sources/howborisusesclaudecode]]
  - [[sources/deep-research-agentic-se-2026]]
---

# Delegation over Guidance

## One-liner
With sufficiently strong models, the most productive mode is to write a crisp brief (goal, constraints, acceptance criteria) and walk away — *not* to pair-program turn-by-turn.

## Origin
Articulated for [[claude-code]] on Opus 4.7 by Cat Wu (Apr 16 2026):

> "The model performs best if you treat it like an engineer you're delegating to, not a pair programmer you're guiding line by line."

It's a mental-model shift, not a feature. Older workflow: describe a step → watch output → correct → describe next step. New workflow: write brief → launch → come back when done (or when the model asks a real question).

## The brief: three things upfront
Cat's recipe:

1. **Goal** — what success looks like in plain language.
2. **Constraints** — non-goals, things not to touch, perf/API contracts.
3. **Acceptance criteria** — how you'll verify the work is done right.

Example (verbatim from the source):
```
Goal: add rate limiting to the /api/login endpoint

Constraints:
- don't modify the DB schema
- keep the existing auth flow unchanged
- use Redis (already configured)

Acceptance criteria:
- 5 req/min per IP, returns 429 on limit
- existing tests still pass
- new test case for the rate-limit behavior
```

## Why now
Two changes converged:

1. **Strong-enough models** — Opus 4.7 plans broadly, reasons longer (default `xhigh` effort), and spawns subagents judiciously. Step-by-step micromanagement actively hurts it.
2. **Verification + auto mode** — the surrounding scaffolding ([[verification-feedback-loop]], [[auto-mode]]) handles the "did it work?" check, so the operator doesn't need to babysit.

Delegation only works once you trust the model + the verification loop + the permission layer enough to walk away. Each prerequisite is recent.

## How this changes operator behavior
- **More tokens upfront, fewer turns**: a complete brief replaces a back-and-forth.
- **Parallelism wins**: if you're not babysitting one session, you can run 5 (or 50). See [[parallel-worktree-fanout]].
- **Plan mode becomes the brief-writer's tool**: iterate on the plan, ratify, then auto-accept the implementation.
- **`/btw` for side-channel questions**: don't break the flow; ask sideways.

## Anti-patterns this fixes
- **Step-by-step prompting**: "now do X" / "now do Y" / "now do Z." Wastes turns; the model could have planned the sequence itself.
- **Premature correction**: jumping in after one suboptimal output. Strong models often self-correct on a longer leash.
- **Vague briefs**: "make this better." Without acceptance criteria the model and the operator never converge.

## When *not* to delegate
- **Genuinely ambiguous problems** where requirements need to be discovered together. Pair-program in plan mode first, then delegate the execution.
- **Tasks you don't know how to verify**. If you can't write acceptance criteria, you can't delegate — clarify the problem first.
- **Learning the codebase**: micro-engagement is the point. Use the `Explanatory` or `Learning` output style.

## The delegation ceiling
The 2026 cross-source data tempers the enthusiasm: developers use AI in ~60% of their work but can *fully* delegate only **0–20%** of tasks. Delegation is the right center of gravity, but it's bounded — the human role concentrates in architecture, direction, quality evaluation, and problem definition, with verification keeping the delegated portion honest. See [[sources/deep-research-agentic-se-2026]] and [[2026-agentic-engineering-operating-model]].

## Related
- [[verification-feedback-loop]] — prerequisite. Delegation without verification = no quality signal.
- [[agentic-developer-experience]] — the runtime of control surfaces that makes walk-away delegation safe.
- [[auto-mode]] — prerequisite. Delegation with permission prompts = pseudo-delegation.
- [[ralph-loop]] — productized delegation: brief + completion condition + walk away.
- [[parallel-worktree-fanout]] — the natural multiplier.

## Sources
- [[sources/howborisusesclaudecode]] — Chapter 10 Tips 5–6 (Cat Wu's framing), Chapter 11 (Opus 4.7 shifts).
