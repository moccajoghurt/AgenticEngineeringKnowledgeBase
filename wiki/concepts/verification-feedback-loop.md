---
type: concept
name: Verification Feedback Loop
aliases: [Self-Verification, Domain-Specific Verification, Closing the Loop]
status: established
first_seen: 2024
tags: [verification, feedback, evaluation, quality]
sources:
  - [[sources/howborisusesclaudecode]]
  - [[sources/deep-research-agentic-se-2026]]
---

# Verification Feedback Loop

## One-liner
Give the agent a way to verify its own work — execute its code, inspect the result, observe the failure, iterate — and output quality jumps 2–3×.

## Why it matters
Boris's stated #1 tip:

> "Probably the most important thing to get great results out of Claude Code — give Claude a way to verify its work. If Claude has that feedback loop, it will 2-3x the quality of the final result."

The analogy: ask a human to build a website without a browser. They'll produce something, but it won't look right. Give them a browser and they iterate until it does. Same dynamic for any agent — without a verification channel, the model is generating into a void.

## How it works by domain

| Domain | Verification channel |
|---|---|
| **Backend / services** | Start the server, run smoke tests, watch logs. Agent needs a known command to do this. |
| **Frontend / web** | Browser automation. In [[claude-code]]: the Chrome extension, the Desktop app's built-in browser, or an MCP wrapping a browser. |
| **CLI / scripts** | Run the script with test inputs, check exit code and output. |
| **Distributed systems** | Point the agent at `docker logs`, container metrics, or a load-test endpoint. |
| **Desktop apps** | Computer-use tooling (screenshot + click + read). |
| **Data / SQL** | Run the query, sample rows, check schema (e.g., `bq` for BigQuery). |

The common shape: a deterministic command the agent can run that produces signal it can read. Tests are the canonical example; browsers, logs, and runtime probes generalize the idea.

## Productization in Claude Code
- **`verify-app` subagent** — pre-built for end-to-end testing.
- **`/go` skill** — "verify (via bash/browser/computer) → `/simplify` → put up PR." Encodes the verification-first workflow as a single command.
- **Stop hook** — run a verification script every time the agent tries to finish; if it fails, the agent keeps going.
- **`/goal`** — completion condition as the verification gate (see [[ralph-loop]]).
- **Chrome extension** — Boris uses it "every time I work on web code."

## Anti-patterns
- **No verification, fast iteration**: the agent will plausibly hallucinate completion. Worse with stronger models — their wrong answers look more right.
- **Verification too expensive to run per iteration**: an hour-long test suite per attempt blocks the loop. Build a cheap fast loop and a slower exhaustive loop; agent runs the fast one frequently, the slow one before declaring done.
- **Verification owned by the model only**: the same model that generated the code judging the code. Use deterministic gates (tests, lints, types) or a separate verifier subagent.

## Why this is *the* lever
Models get smarter every year. The biggest variance between teams getting great vs. mediocre results isn't model choice — it's whether the model has a way to close the loop. Verification is the universal multiplier: it makes any model better, and it scales (a scheduled agent at 3am has no human to ask; the verification loop is the only thing keeping it honest).

## Structural form
The [[generator-evaluator]] architecture is this principle scaled to multi-agent, long-running runs: a separate evaluator agent (not the generator) validates each chunk against a negotiated "sprint contract." Anthropic's 2026 harness finding adds a key caveat — the separate evaluator is only worth its cost when the task exceeds the model's reliable solo boundary; for bounded tasks a single deterministic gate suffices. See [[sources/deep-research-agentic-se-2026]].

## Related
- [[generator-evaluator]] — the structural, multi-agent form of this principle.
- [[ralph-loop]] — uses verification as the loop-exit condition.
- [[scheduled-agents]] — verification is mandatory for unattended runs.
- [[delegation-over-guidance]] — delegation only works if the agent can verify its own work without coming back for guidance.
- [[hooks]] — `Stop` hook as the verification interceptor.

## Sources
- [[sources/howborisusesclaudecode]] — Chapter 1 Tip 13, Chapter 9 Tip 6, Chapter 11 Tip 6.
