---
type: capability
name: Subagents
aliases: [Sub-Agents, Custom Agents, Agent Personas]
status: established
first_seen: 2025
tags: [delegation, parallelism, claude-code]
sources:
  - [[sources/howborisusesclaudecode]]
---

# Subagents

## One-liner
A subagent is an agent invoked from inside another agent's session — with its own system prompt, tool allowlist, and (optionally) isolated worktree — used to delegate scoped subtasks while keeping the main agent's context clean.

## How they're defined (Claude Code)
Drop a markdown file in `.claude/agents/`. Frontmatter declares the persona:

```markdown
---
name: ReadOnly
description: Read-only agent restricted to the Read tool only
color: blue
tools: Read
model: haiku
isolation: worktree
---

You are a read-only agent that cannot edit files or run bash.
```

Fields seen in the wild:

- `name`, `description`, `color`
- `tools` — allowlist (and `--disallowed-tools`)
- `model` — pin to e.g. Haiku for cheaper subagent work
- `permission-mode` — e.g. `dontAsk` for sandboxed runs
- `isolation: worktree` — always runs in its own git worktree

Built-in subagents seen on Boris's team: `code-simplifier`, `verify-app`, `code-architect`, `build-validator`, `oncall-guide`, `sentry-errors`.

## Three things subagents are good for

### 1. Context isolation
Spawn a subagent to handle a noisy task (logs, file searches, refactor passes) so the main agent's window stays focused on the high-level work. The subagent returns a summary; the main agent never sees the noise.

### 2. Specialization
Different system prompts for different jobs: a `code-architect` that reviews structure, a `verify-app` that runs end-to-end tests, a `sentry-errors` that knows how to query Sentry. Each is purpose-built and tool-restricted.

### 3. Parallelism
Subagents fan out. Append "use subagents" to a prompt and the model spawns several in parallel — explore the codebase, run migrations across files, or generate alternative implementations. Pairs naturally with [[parallel-worktree-fanout]] when subagents are configured with `isolation: worktree`.

## Invoking them
- Naturally: "use the sentry-errors agent."
- Explicitly: `claude --agent=ReadOnly` at launch, or set the `agent` field in `settings.json` to change the default agent for the main conversation.
- Programmatically: "use 5 subagents to explore the codebase" — the model decides on the spawn count and tasks.

## When to use
- Subtasks with a different tool surface than the main task.
- Anything you'd be willing to run as a black box ("come back with the answer / the diff / the failure log").
- Repeatable workflows that benefit from a fixed system prompt (verification, simplification, code review).

## When *not* to use
- Trivial work the main agent can do in 1–2 turns — subagent overhead isn't free.
- Tightly-coupled tasks needing the main agent's full context — the subagent doesn't see it.
- "Just to feel safe": don't sprinkle subagents everywhere. They add coordination cost.

## Opus 4.7 caveat
Per the source's Chapter 11 Tip 7, Opus 4.7 is "more judicious about delegation" — for tasks like "refactor across 40 files," explicitly request parallel subagents. Anti-pattern: don't ask 4.7 to spawn subagents for refactoring a single visible function.

## Related
- [[parallel-worktree-fanout]] — subagents + `isolation: worktree` is the worker shape.
- [[hooks]] — `PermissionRequest` hook can route a subagent's permission asks to Slack / a stronger model.
- [[verification-feedback-loop]] — `verify-app` and code-review subagents are the productized verification layer.
- [[delegation-over-guidance]] — subagents are the structural form of delegation.

## Implementations
- [[claude-code]] — `.claude/agents/*.md`, `claude --agent=`, `/agents` browser.
- Conceptually mirrored by "tools that are themselves agents" in most modern frameworks (LangGraph, Agents SDK, etc. — to be ingested).

## Sources
- [[sources/howborisusesclaudecode]] — Chapter 1 Tip 8, Chapter 2 Tip 8, Chapter 3 Tip 4, Chapter 4 Tip 4, Chapter 9 Tip 14.
