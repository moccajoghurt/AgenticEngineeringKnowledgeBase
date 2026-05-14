# Log

Append-only record of operations on the wiki. Heading format: `## [YYYY-MM-DD] <op> | <subject>`.

`grep "^## \[" wiki/log.md | tail -20` gives a clean recent-history view.

---

## [2026-05-13] scaffold | initial wiki structure
- Created [[CLAUDE]] (schema), [[wiki/index|index]], [[wiki/log|log]], [[overview]].
- Established directory layout: `raw/` (flat, with `raw/assets/` for images) and `wiki/{patterns,architectures,frameworks,concepts,capabilities,evaluation,people,orgs,sources,comparisons,syntheses,assets}`.
- Revised: flattened `raw/` (dropped `papers/articles/talks/docs/threads`) — source type lives in frontmatter, not in folder structure.
- Domain scope set: patterns, architectures, frameworks, capabilities, context engineering, memory, evaluation, operations, prompting — all in service of building/running LLM agents.
- Next: first ingest. Suggested seed sources in [[overview]].

## [2026-05-14] ingest | howborisusesclaudecode.com — Boris Cherny's Claude Code workflow
- Source: [[sources/howborisusesclaudecode]] (raw: `raw/howborisusesclaudecode-com.md`, ~65KB, 89 tips across 14 chapters).
- New person/org: [[boris-cherny]], [[anthropic]] (stub).
- New framework: [[claude-code]].
- New patterns: [[parallel-worktree-fanout]], [[ralph-loop]], [[scheduled-agents]].
- New concepts: [[claude-md]], [[verification-feedback-loop]], [[delegation-over-guidance]], [[context-compaction]].
- New capabilities: [[subagents]], [[hooks]], [[auto-memory]], [[auto-mode]].
- Updated: [[wiki/index|index]] (all new entries indexed).
- Triggering query: "how does Boris Cherny achieve 1000 agents at night — what tech stack?" Answer: `/batch` fans out to dozens/hundreds/thousands of worktree-isolated agents; `/loop` and `/schedule` cycle nightly maintenance (e.g., `/loop 5m /babysit`); Routines handle event-driven cloud runs; auto mode + `/goal` + verification subagents make the fleet unattended-safe.
- Open questions filed on the source page: classifier false-negative rate in auto mode; practical fan-out ceiling before coordination cost dominates; auto-memory vs hand-tended CLAUDE.md over 6 months; reconciling the "few thousand at night" interview claim with the site's "dozens at all times" framing.
- Stub created: [[mcp]] (referenced in [[claude-code]] and [[anthropic]] but no page yet — flag for a future MCP-focused ingest).
