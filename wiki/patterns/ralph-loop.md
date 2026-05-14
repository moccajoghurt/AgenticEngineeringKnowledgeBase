---
type: pattern
name: Ralph Loop
aliases: [Completion-Condition Loop, Goal Loop, Stop-Intercept Loop]
status: established
first_seen: 2024
tags: [autonomy, long-running, claude-code]
sources:
  - [[sources/howborisusesclaudecode]]
---

# Ralph Loop

## One-liner
Run an agent in a loop until a declared completion condition is satisfied, intercepting each "I'm done" with a self-check.

## Why "Ralph"
Named after Geoffrey Huntley's *ralph-wiggum* community plugin (a reference to *The Simpsons*' "me fail English? that's unpossible") — the loop keeps the agent honest about whether it's actually finished. The pattern predates the plugin; the plugin made it teachable and popularized the name.

## How it works
Two pieces:

1. **A completion condition** — a predicate the operator declares upfront ("all tests in `test/auth` pass and lint is clean").
2. **An interceptor on the agent's stop event** — every time the agent tries to finish, the predicate is re-evaluated against the current transcript / repo state. If true, exit with "Goal achieved." If false, the agent gets a nudge ("not done yet, keep going") and continues.

Three implementation styles in [[claude-code]]:

- **`/goal <condition>`** — first-class skill: the agent self-checks against the condition each turn.
- **Stop hook** — programmatic gate: run your test suite, hit a CI endpoint, check anything you can shell out to.
- **`ralph-wiggum` plugin** — community precursor; same idea, plugin-shaped.

## When to use
- Long-running tasks where "done" is verifiable (tests pass, build succeeds, benchmark hit).
- Refactors that touch many files and you want a single "stop when clean" guarantee.
- Overnight runs where the operator won't be there to nudge.

## When to avoid
- Open-ended exploration ("what could we do about X?") — there's no condition to satisfy.
- Tasks where the verification step is more expensive than the work (running an hour-long test suite per iteration is wasteful).
- When the predicate is fuzzy or model-judged on subjective criteria — the loop will declare victory prematurely or never.

## Variants & extensions
- **Hard predicate** (exit codes, CI green) — strongest. Operator trusts the gate.
- **Model-judged predicate** — weaker; the same model that wrote the code is checking it. Use a separate verifier subagent if you go this route.
- **Hybrid**: hard predicate as primary gate, model-judged review as secondary signal.
- **Combined with [[parallel-worktree-fanout]]**: each fan-out worker gets its own `/goal`; the fleet finishes when every worker exits.
- **Combined with [[auto-mode]]**: the loop only runs unattended if permission prompts don't block it.

## Implementations
- [[claude-code]] — `/goal` skill, Stop hook, `ralph-wiggum` plugin.
- Generic pattern in any agent framework with a stop-event interceptor.

## Critique / failure modes
- **Cost runaway** — if the condition can't be met, the agent will keep burning tokens until a budget limits it. Always pair with a max-iteration or token cap.
- **False victory** — model-judged predicates over-trust. Prefer hard gates.
- **Stuck loops** — agent makes no progress between iterations. Add a "novelty" check: if N consecutive iterations produce no diff, abort.

## Sources
- [[sources/howborisusesclaudecode]] — Chapter 12 Tip 2 (`/goal`), Chapter 1 Tip 12 (ralph-wiggum plugin reference).
