---
type: concept
name: Agent Instruction Files
aliases: [Durable Guidance Files, Context Files, Steering Files, Intent Files]
status: established
first_seen: 2024
tags: [memory, prompting, durable-context, cross-vendor, intent]
sources:
  - [[sources/deep-research-agentic-se-2026]]
---

# Agent Instruction Files

## One-liner
The cross-vendor family of repo-native Markdown files that carry **durable guidance** — project context, conventions, and what "good" looks like — auto-loaded into every agent session. [[claude-md|CLAUDE.md]] is the Claude-specific instance; the pattern is industry-wide.

## The family
Every major 2026 agent platform ships a durable-guidance file as the bottom layer of its stack:

| Vendor | File(s) | Notes |
|---|---|---|
| Anthropic | `CLAUDE.md` | Layered from cwd up to home; see [[claude-md]] |
| OpenAI Codex | `AGENTS.md` | Durable project guidance, separate from subagents/worktrees/automations |
| GitHub Copilot | `copilot-instructions.md`, path-scoped `.instructions.md` | Repo-wide and per-path; separate from `.github/agents/*.agent.md` |
| AWS Kiro | steering files | Separate from specs and hooks |
| Google (agent mode / Antigravity) | Markdown context files | Plus reusable instructions/skills |

`AGENTS.md` is emerging as a quasi-neutral convention adopted beyond a single vendor.

## What they hold
The durable, slow-changing part of intent:

- **Hard rules** and conventions (build tools, code style, structure).
- **Workflow steps** with exact commands.
- **Anti-patterns** the team has codified so the model stops repeating them.
- Project context: what the system is, who it serves, the definition of done.

What they should **not** hold: per-task framing (that's a spec — see [[spec-driven-development]]) or long-running execution logic (that's workflows/automation). Keeping these separate is the core 2026 design split — see [[2026-agentic-engineering-operating-model]].

## Why it's one pattern, not many
The 2026 report's key observation: the fragmentation across `CLAUDE.md` / `AGENTS.md` / `copilot-instructions.md` / steering files is **surface variation on one move** — give the agent context that lasts, separate from the code and from the task. There is no universal "intent file" standard, but there is a universal *intent-file role*.

## Sharp edges
- **Drift** — files accumulate, contradict, go stale. Same failure mode across every vendor; ruthless periodic editing is the maintenance tax. [[auto-memory]] attempts to automate this for Claude.
- **Token cost** — loaded every session; keep tight (Boris's project file is ~4k tokens).
- **Single source of truth** — don't sprinkle the same rule across the file, hooks, *and* slash commands.
- **Strategically-wrong durable guidance** propagates to every session — higher blast radius than a one-off spec.

## Related
- [[claude-md]] — the canonical, deeply-documented instance.
- [[spec-driven-development]] — the per-task layer above durable guidance.
- [[agentic-developer-experience]] — "context that lasts" is the first of the four ADX pillars.
- [[auto-memory]] — the auto-managed sibling to a hand-tended file.
- [[hooks]] — `SessionStart` hooks can inject context dynamically alongside the static file.

## Sources
- [[sources/deep-research-agentic-se-2026]] — cross-vendor comparison of durable-guidance surfaces.
