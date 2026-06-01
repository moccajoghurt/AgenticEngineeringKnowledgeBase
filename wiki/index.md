# Index

_Last updated: 2026-05-31_

The catalog of every page in this wiki. Keep one line per page: `[[link]] — one-line hook`.

## Overview
- [[overview]] — top-level orientation: what agentic engineering is and how this wiki is organized.

## Patterns
- [[parallel-worktree-fanout]] — N agents on isolated git worktrees so edits can't conflict; the "5 tabs" pattern productized as Agent View.
- [[ralph-loop]] — completion-condition loop that intercepts the agent's stop and self-checks until the condition holds.
- [[scheduled-agents]] — agents on cron/event triggers: `/loop` (local), `/schedule` (cloud), Routines (event-driven).

## Architectures
- [[generator-evaluator]] — separate the producer agent from the judge agent; planner/generator/evaluator + "sprint contract"; evaluator only worth its cost beyond the model's solo boundary.

## Frameworks
- [[claude-code]] — Anthropic's terminal-first coding agent; the in-house exemplar of how to build and use agents in 2026.

## Concepts
- [[agent-instruction-files]] — the cross-vendor durable-guidance file family (`CLAUDE.md`, `AGENTS.md`, `copilot-instructions.md`, steering files); one intent-file role, many surfaces.
- [[agentic-developer-experience]] — ADX: the delegation runtime + governance layer; "mission control for software agents," four pillars.
- [[claude-md]] — markdown rule file checked into the repo; agent-correction discipline that compounds over time.
- [[context-compaction]] — rewind > correct; `/compact` vs `/clear`; lower your auto-compact threshold below the rot zone.
- [[delegation-over-guidance]] — write a crisp brief, walk away; the Opus-4.7-era operator mode; bounded by the 0–20% full-delegation ceiling.
- [[spec-driven-development]] — specs/prompts as versioned first-class artifacts; "fix the spec first"; intent-driven as the emerging extension.
- [[verification-feedback-loop]] — give the agent a way to verify its own work; 2-3× quality lift.

## Capabilities
- [[subagents]] — scoped agent personas with their own system prompt and tools, optionally worktree-isolated.
- [[hooks]] — shell interceptors on agent lifecycle events (SessionStart/PreToolUse/PostToolUse/Stop/PermissionRequest/PostCompact/Worktree*).
- [[auto-memory]] — `/memory` + `/dream`; agent-managed cross-session memory with REM-style consolidation.
- [[auto-mode]] — classifier-mediated permission decisions; the unlock for serious parallelism.

## Evaluation
_None yet._

## People
- [[boris-cherny]] — creator and Head of Claude Code at Anthropic; canonical reference workflow.

## Orgs
- [[anthropic]] — Claude foundation models; Claude Code; MCP. Lab behind most agent primitives covered here.

## Sources
- [[sources/deep-research-agentic-se-2026]] — deep-research synthesis on where agentic software engineering is heading in 2026; intent + control loops, not intent alone.
- [[sources/howborisusesclaudecode]] — community-curated digest of Boris Cherny's workflow; 89 tips across 14 chapters.

## Comparisons
_None yet._

## Syntheses
- [[2026-agentic-engineering-operating-model]] — the six-layer stack the field converged on; the loop-vs-spec decision rule.
