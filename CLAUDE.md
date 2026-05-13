# Agentic Engineering Knowledge Base

This repo is an LLM-maintained wiki tracking the state of the art in **agentic engineering** — patterns, architectures, frameworks, and techniques for building, running, and operating LLM agents.

The pattern is described in [`llm-wiki.md`](./llm-wiki.md). This file is the schema: it tells you (the LLM) how the wiki is structured and what to do when ingesting sources, answering queries, or linting.

## Domain scope

In scope:
- **Patterns**: ReAct, Reflexion, Tree of Thoughts, Plan-and-Execute, multi-agent orchestration, self-consistency, chain-of-verification, debate, etc.
- **Architectures**: single-agent loops, hierarchical/supervisor agents, swarms, hand-off patterns, subagents, long-running loops (Ralph), router agents.
- **Frameworks & runtimes**: Claude Code, Claude Agent SDK, OpenAI Agents SDK, LangGraph, AutoGen, CrewAI, LlamaIndex agents, Pydantic AI, smolagents, Strands, Mastra, OpenCode, Aider, Cursor agents, Devin, Codex, etc.
- **Capabilities**: tool use, MCP (Model Context Protocol), code execution, browser use / computer use, file editing, RAG / agentic RAG, search, memory systems.
- **Context engineering**: prompt caching, context compaction, summarization, retrieval, sub-agent delegation, context-window management.
- **Memory**: short-term scratchpads, episodic, semantic, procedural; vector stores, file-based memory, graph memory.
- **Evaluation**: agent benchmarks (SWE-bench, WebArena, GAIA, τ-bench), LLM-as-judge, trajectory eval, regression harnesses.
- **Operations**: observability/tracing (Langfuse, Braintrust, LangSmith, Arize), cost/latency, safety, guardrails, sandboxing.
- **Prompting**: system-prompt design, role conditioning, output formats, structured outputs, JSON mode, thinking/reasoning modes.

Out of scope (or only when relevant to agents):
- Pure model training/pretraining details.
- Foundational ML theory unrelated to agent behavior.
- Generic software engineering not specific to agentic systems.

## Architecture

Three layers, matching `llm-wiki.md`:

1. **`raw/`** — immutable source documents. You read; you never modify.
2. **`wiki/`** — LLM-generated markdown. You own this entirely.
3. **`CLAUDE.md`** (this file) — the schema. Co-evolved with the user.

### Directory layout

```
raw/                        # source documents (immutable)
  papers/                   # research papers (PDFs and/or extracted markdown)
  articles/                 # blog posts, articles (markdown via Obsidian Web Clipper)
  talks/                    # talk transcripts, conference notes
  docs/                     # official framework/tool docs
  threads/                  # tweet threads, forum discussions
  assets/                   # downloaded images referenced by raw/ documents

wiki/
  index.md                  # content catalog — updated on every ingest
  log.md                    # chronological log — append-only
  overview.md               # top-level orientation page for the domain
  patterns/                 # one page per pattern (e.g., react.md, reflexion.md)
  architectures/            # one page per architecture (e.g., supervisor-agent.md)
  frameworks/               # one page per framework (e.g., langgraph.md, claude-code.md)
  concepts/                 # cross-cutting concepts (e.g., context-compaction.md, mcp.md)
  capabilities/             # tool use, memory, code-exec, browser-use, etc.
  evaluation/               # benchmarks and eval methodology
  people/                   # notable researchers/practitioners, when relevant
  orgs/                     # labs, companies shipping agentic systems
  sources/                  # one summary page per ingested source
  comparisons/              # cross-cuts: e.g., react-vs-reflexion.md
  syntheses/                # higher-level synthesis pages (e.g., 2026-state-of-agents.md)
  assets/                   # diagrams/images authored or referenced by wiki pages
```

Create subdirectories lazily — only when there's at least one page to put in them.

## Naming and linking conventions

- Filenames: `kebab-case.md`. Stable, descriptive, no dates in filenames (dates go in frontmatter and log).
- Synthesis pages may use a date prefix: `2026-05-state-of-agents.md`.
- Source summary pages: `sources/<author-or-org>-<short-title>.md` (e.g., `sources/anthropic-building-effective-agents.md`).
- Cross-references use Obsidian-style wikilinks: `[[react]]`, `[[frameworks/langgraph|LangGraph]]`. Prefer bare wikilinks (`[[react]]`) over piped aliases unless the display text genuinely differs.
- Every wiki page should have at least one inbound link from `index.md` or another page. Orphans are flagged at lint time.

## Page templates

### Source summary (`wiki/sources/*.md`)

```markdown
---
type: source
title: "Building Effective Agents"
authors: [Erik Schluntz, Barry Zhang]
org: Anthropic
published: 2024-12-19
ingested: 2026-05-13
source_kind: article            # article | paper | talk | docs | thread | video
source_path: raw/articles/anthropic-building-effective-agents.md
url: https://www.anthropic.com/research/building-effective-agents
tags: [patterns, orchestration, workflows]
---

# Building Effective Agents — Anthropic (2024)

## TL;DR
2–4 sentences. The thesis and what's novel.

## Key claims
- Bullet list of the load-bearing claims, each as a complete sentence.

## Patterns / concepts introduced
- [[patterns/prompt-chaining]] — described here as ...
- [[patterns/routing]] — ...
- [[patterns/orchestrator-workers]] — ...

## Quotes worth keeping
> Verbatim, with a short note on why it matters.

## Connections
- Contrasts with [[react]] in that ...
- Extends ideas from [[source-name]].

## Open questions
- ...
```

### Pattern / architecture / concept page

```markdown
---
type: pattern                   # pattern | architecture | concept | capability | framework | benchmark | person | org
name: ReAct
aliases: [Reasoning and Acting]
status: established             # emerging | established | superseded
first_seen: 2022-10
tags: [reasoning, tool-use]
sources:
  - [[sources/yao-react]]
  - [[sources/anthropic-building-effective-agents]]
---

# ReAct

## One-liner
The agent interleaves reasoning steps ("Thought") with actions ("Action") and observations from the environment.

## How it works
Brief description with a minimal pseudo-trace or code sketch.

## When to use
- Best for ...
- Avoid when ...

## Variants & extensions
- [[reflexion]] adds self-critique on failure.
- [[plan-and-execute]] decouples planning from acting.

## Implementations
- [[frameworks/langgraph]] — `create_react_agent`.
- [[frameworks/claude-code]] — implicit in the tool-use loop.

## Critique / known failure modes
- ...

## Sources
- [[sources/yao-react]] (original paper)
- ...
```

### Framework page

```markdown
---
type: framework
name: LangGraph
vendor: LangChain
language: [python, typescript]
license: MIT
status: active
tags: [orchestration, graph]
---

# LangGraph

## What it is
1–2 sentences.

## Mental model
The graph primitives, state model, control flow.

## Strengths
## Weaknesses / sharp edges
## Patterns it makes easy
- [[supervisor-agent]]
- [[orchestrator-workers]]

## Comparable to
- [[frameworks/autogen]], [[frameworks/crewai]]

## Sources
- [[sources/...]]
```

### Comparison page

```markdown
---
type: comparison
compares: [react, reflexion]
created: 2026-05-13
---

# ReAct vs Reflexion

| Aspect | [[react]] | [[reflexion]] |
|---|---|---|
| ... | ... | ... |

## Synthesis
When to reach for one vs the other.
```

Frontmatter is the contract for Dataview queries — keep keys consistent across pages of the same `type`.

## Operations

### Ingest

Trigger: user drops a file into `raw/` (or pastes a URL/PDF/text and asks to ingest), then says something like "ingest this".

Steps:
1. **Read the source fully.** Don't skim. If it's a PDF, read with the `pages` parameter for anything over 10 pages. If it's a long article, read the whole thing.
2. **Discuss key takeaways with the user before writing.** A short message: thesis, 3–5 key claims, what's new vs what's known, candidate links. Wait for the user's steer unless they've told you to proceed autonomously.
3. **Write the source summary page** at `wiki/sources/<slug>.md` using the source template.
4. **Update or create downstream pages** — every pattern, framework, concept, person, or benchmark introduced by the source gets either a new page or an additive update to an existing page. A single ingest typically touches 5–15 pages.
5. **Update cross-references** — add `[[backlinks]]` from the new/updated pages to the source, and from related existing pages to the new ones.
6. **Update `wiki/index.md`** — add entries for any new pages under the right category.
7. **Append to `wiki/log.md`** — one entry, format below.
8. **Report back** with a short summary of pages touched.

If new information contradicts an existing claim in the wiki: don't silently overwrite. Add a `> [!note]` callout (or a brief inline note) capturing the disagreement and citing both sources. Let the user resolve it, or resolve it explicitly and note the resolution.

### Query

Trigger: user asks a question that should be answered from the wiki.

Steps:
1. Read `wiki/index.md` first to locate relevant pages.
2. Read the relevant wiki pages (not the raw sources — the wiki is supposed to be sufficient). If the wiki is thin on the topic, say so and offer to ingest more sources.
3. Synthesize an answer with `[[wikilinks]]` to the pages cited.
4. **Offer to file the answer back** if it's a non-trivial synthesis, comparison, or analysis. Good destinations: `wiki/comparisons/`, `wiki/syntheses/`, or as a new concept page.

### Lint

Trigger: user says "lint the wiki" (or runs on a schedule).

Checks:
- **Orphans**: pages with no inbound `[[link]]`.
- **Broken links**: `[[link]]` to a non-existent page.
- **Stub pages**: pages under ~100 words or marked `status: stub`.
- **Stale claims**: pages whose newest cited source is significantly older than the latest ingest in the same area.
- **Missing pages**: concepts/patterns/frameworks mentioned across multiple pages but lacking their own page.
- **Frontmatter drift**: pages of the same `type` with inconsistent keys.
- **Contradictions**: claims that conflict between pages (best-effort; this one is the hardest).
- **Index drift**: `wiki/index.md` entries that point to deleted/renamed pages, or pages that exist but aren't indexed.

Output a prioritized punch list. Offer to fix the mechanical items (broken links, index drift, frontmatter) immediately; leave content fixes for the user to direct.

## `index.md` format

Organized by category, alphabetical within. One line per page: link, then em dash, then a one-line hook.

```markdown
# Index

_Last updated: 2026-05-13_

## Overview
- [[overview]] — top-level orientation: what agentic engineering is and how this wiki is organized.

## Patterns
- [[react]] — interleave reasoning, action, observation.
- [[reflexion]] — self-critique after failed trajectories.
- ...

## Architectures
- ...

## Frameworks
- ...

## Concepts
- ...

## Capabilities
- ...

## Evaluation
- ...

## Sources
- [[sources/yao-react]] — original ReAct paper (Yao et al., 2022).
- ...

## Comparisons
- ...

## Syntheses
- ...
```

## `log.md` format

Append-only. One entry per operation. Heading line starts with `## [YYYY-MM-DD] <op> | <subject>` so it's greppable.

```markdown
## [2026-05-13] ingest | Anthropic — Building Effective Agents
- Source: [[sources/anthropic-building-effective-agents]]
- New pages: [[patterns/prompt-chaining]], [[patterns/routing]], [[patterns/orchestrator-workers]], [[patterns/evaluator-optimizer]].
- Updated: [[overview]], [[react]] (cross-ref), [[index]].
- Open questions: how does "orchestrator-workers" relate to LangGraph supervisor?

## [2026-05-13] query | When should I use multi-agent vs single-agent?
- Read: [[patterns/orchestrator-workers]], [[architectures/supervisor-agent]], [[syntheses/single-vs-multi-agent]].
- Filed answer: [[syntheses/single-vs-multi-agent]] (new).

## [2026-05-14] lint | weekly health check
- Orphans: [[concepts/foo]].
- Stubs: [[frameworks/bar]].
- Resolved: fixed 3 broken links in [[index]].
```

`grep "^## \[" wiki/log.md | tail -20` gives a clean recent-history view.

## House style

- **Default to terse.** Wiki prose is reference material, not essays. Bullets and short paragraphs over walls of text.
- **Cite, don't paraphrase invisibly.** Every load-bearing claim should be traceable to a `[[sources/...]]` page (and from there to a raw document).
- **One canonical page per concept.** If you find yourself writing the same explanation in two pages, extract it into a third and link.
- **Prefer adding to existing pages over creating new ones**, unless the new concept is genuinely first-class. Stub-heavy wikis rot fast.
- **Date everything in frontmatter** (`ingested`, `created`, `updated`). Filenames stay clean.
- **Wikilinks over markdown links** for internal references — they survive renames better in Obsidian.
- **No code-fence diagrams when an ASCII sketch will do.** No emoji unless quoting a source.
- **Status field on emerging-tech pages** (`emerging | established | superseded`) — agentic engineering moves fast; flag what's bleeding-edge.

## When in doubt

This schema is a starting point, not a contract. If a convention here is getting in the way of a clean wiki, flag it to the user and propose an edit to this file. The schema is co-evolved.
