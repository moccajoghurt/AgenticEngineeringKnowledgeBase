# Index

_Last updated: 2026-05-14_

The catalog of every page in this wiki. Keep one line per page: `[[link]] — one-line hook`.

## Overview
- [[overview]] — top-level orientation: what agentic engineering is and how this wiki is organized.

## Patterns
- [[parallel-worktree-fanout]] — N agents on isolated git worktrees so edits can't conflict; the "5 tabs" pattern productized as Agent View.
- [[ralph-loop]] — completion-condition loop that intercepts the agent's stop and self-checks until the condition holds.
- [[scheduled-agents]] — agents on cron/event triggers: `/loop` (local), `/schedule` (cloud), Routines (event-driven).

## Architectures
_None yet._

## Frameworks
- [[claude-code]] — Anthropic's terminal-first coding agent; the in-house exemplar of how to build and use agents in 2026.

## Concepts
- [[claude-md]] — markdown rule file checked into the repo; agent-correction discipline that compounds over time.
- [[verification-feedback-loop]] — give the agent a way to verify its own work; 2-3× quality lift.
- [[delegation-over-guidance]] — write a crisp brief, walk away; the Opus-4.7-era operator mode.
- [[context-compaction]] — rewind > correct; `/compact` vs `/clear`; lower your auto-compact threshold below the rot zone.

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
- [[sources/howborisusesclaudecode]] — community-curated digest of Boris Cherny's workflow; 89 tips across 14 chapters.

## Comparisons
_None yet._

## Syntheses
_None yet._
