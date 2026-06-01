---
type: org
name: Anthropic
hq: San Francisco, CA
focus: [foundation-models, agentic-systems, ai-safety]
status: active
tags: [labs, foundation-models]
sources:
  - [[sources/howborisusesclaudecode]]
---

# Anthropic

## What they ship (agent-relevant)
- **Claude** foundation-model family — Opus / Sonnet / Haiku (latest generation: Claude Opus 4.8 as of May 2026).
- **[[claude-code]]** — terminal-first coding agent; the in-house exemplar of how Anthropic thinks agents should be built and used. The Opus 4.8 release adds dynamic workflows that can plan work and run hundreds of parallel subagents in a single session (per [[sources/deep-research-agentic-se-2026]]).
- **Model Context Protocol (MCP)** — open standard for tool/context plumbing, originated here. (No page yet — see [[sources/deep-research-agentic-se-2026]] context; flagged as the next high-value ingest.)
- **Claude Agent SDK** — programmatic agent construction; descended from internal Claude Code primitives.
- **Routines** — cloud-side scheduled / event-driven agent runs (research preview, Apr 14 2026).

## Why they matter to this wiki
Anthropic publishes a lot of canonical agentic-engineering guidance: *Building Effective Agents* (Dec 2024), *How we built our multi-agent research system* (2025), the Claude Code docs. They also dogfood: the Claude Code team builds Claude Code with Claude Code, and internal usage drives product decisions (e.g., `/loop` and `/schedule` arose from internal automation needs).

## Stub
This page is a stub. Expand when a dedicated source is ingested.

## Sources
- [[sources/howborisusesclaudecode]]
