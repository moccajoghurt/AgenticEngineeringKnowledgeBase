---
type: overview
updated: 2026-05-31
---

# Overview — Agentic Engineering

This wiki tracks the state of the art in **agentic engineering**: the discipline of building, running, and operating LLM agents — software that uses language models to reason, act with tools, and pursue goals over multiple steps.

## How this wiki is organized

- **[[patterns/|Patterns]]** — reusable techniques (ReAct, Reflexion, prompt chaining, routing, orchestrator–workers, evaluator–optimizer, plan-and-execute, debate, self-consistency, chain-of-verification, …).
- **[[architectures/|Architectures]]** — system shapes (single-agent loop, supervisor, swarm, hierarchical, hand-off, long-running loops).
- **[[frameworks/|Frameworks]]** — runtimes and SDKs (Claude Code, Claude Agent SDK, OpenAI Agents SDK, LangGraph, AutoGen, CrewAI, smolagents, Pydantic AI, OpenCode, Aider, …).
- **[[concepts/|Concepts]]** — cross-cutting ideas (context engineering, prompt caching, MCP, memory, sandboxing, …).
- **[[capabilities/|Capabilities]]** — what agents can do (tool use, code execution, browser/computer use, file editing, retrieval).
- **[[evaluation/|Evaluation]]** — benchmarks and methodology (SWE-bench, WebArena, GAIA, τ-bench, LLM-as-judge, trajectory eval).
- **[[sources/|Sources]]** — one summary per ingested document. Every claim in this wiki should trace back here.
- **[[comparisons/|Comparisons]]** — head-to-head cross-cuts (e.g., ReAct vs Reflexion, LangGraph vs AutoGen).
- **[[syntheses/|Syntheses]]** — higher-level analyses that combine multiple pages (e.g., "single-agent vs multi-agent: when does each win").

The schema and conventions live in [[CLAUDE]]. The catalog is [[wiki/index|index]]. The chronological log is [[wiki/log|log]].

## Working with this wiki

- **Ingest a source**: drop it into `raw/` (or paste a URL), then ask Claude to ingest it. Expect 5–15 pages to be touched.
- **Ask a question**: Claude reads the wiki first, the raw sources only if the wiki is thin. Non-trivial answers can be filed back as new pages.
- **Lint**: ask Claude to health-check the wiki — orphans, broken links, stubs, contradictions, missing pages.

## Seed sources to consider

When this wiki is fresh, these are reasonable starting points to ingest (in roughly increasing depth):

1. Anthropic — *Building Effective Agents* (2024) — patterns: prompt chaining, routing, parallelization, orchestrator–workers, evaluator–optimizer.
2. Anthropic — *How we built our multi-agent research system* (2025).
3. OpenAI — *A practical guide to building agents* (2025).
4. Yao et al. — *ReAct: Synergizing Reasoning and Acting* (2022).
5. Shinn et al. — *Reflexion: Language Agents with Verbal Reinforcement Learning* (2023).
6. Wang et al. — *Voyager: An Open-Ended Embodied Agent with LLMs* (2023).
7. Park et al. — *Generative Agents* (2023).
8. *Model Context Protocol* — spec + Anthropic announcement.
9. *Claude Code* — official docs and skills/subagents/hooks pages.
10. Cognition — *Don't Build Multi-Agents* (2025).
11. Sierra — τ-bench paper.
12. Princeton — *SWE-bench / SWE-agent*.

This list is not authoritative — replace as the field moves.

## Status

- 2026-05-14 — first ingest: [[sources/howborisusesclaudecode]] seeded [[claude-code]], [[boris-cherny]], [[anthropic]], and 10 pattern/concept/capability pages.
- 2026-05-31 — ingest: [[sources/deep-research-agentic-se-2026]] added the [[2026-agentic-engineering-operating-model]] synthesis, [[generator-evaluator]] (first architecture page), and concepts [[spec-driven-development]], [[agent-instruction-files]], [[agentic-developer-experience]].

See [[wiki/log|log]] for the full punch list.
