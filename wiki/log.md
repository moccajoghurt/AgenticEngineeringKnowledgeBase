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

## [2026-05-31] ingest | deep-research report — Where Agentic Software Engineering Is Heading in 2026
- Source: [[sources/deep-research-agentic-se-2026]] (raw: `raw/deep-research-report.md`, deep-research harness output synthesizing Anthropic/OpenAI/GitHub/Google/AWS/Microsoft/Thoughtworks 2026 docs).
- Scope: lean build-out (user steer). Vendor org/framework pages deferred — mentioned inline only.
- New synthesis: [[2026-agentic-engineering-operating-model]] (centerpiece — the six-layer stack + loop-vs-spec decision rule).
- New concepts: [[spec-driven-development]] (SDD/SPDD/intent-driven), [[agent-instruction-files]] (cross-vendor durable-guidance file family), [[agentic-developer-experience]] (ADX).
- New architecture: [[generator-evaluator]] (first page in the Architectures section; planner/generator/evaluator + sprint contract + evaluator-cost boundary).
- Updated cross-refs: [[verification-feedback-loop]] (+ generator/evaluator structural form), [[claude-md]] (+ agent-instruction-files family), [[delegation-over-guidance]] (+ 0–20% delegation ceiling, + ADX), [[overview]] (status), [[wiki/index|index]].
- Contradiction-watch: report says NO universal "intent file" standard exists — recorded as a `> [!note]` on [[spec-driven-development]] so we don't over-claim intent-driven development as settled.
- Missing-pages flagged for future ingests (no dedicated source yet): OpenAI Codex, GitHub Copilot agent, Google Antigravity / Gemini Managed Agents, AWS Kiro, Microsoft Agent Framework, Thoughtworks SPDD. Orgs `openai`/`github`/`google`/`microsoft`/`aws` not yet created.
- Open questions filed on source page: will an intent-file standard emerge or stay fragmented; durability of preview-stage surfaces; paywalled-excerpt limitation on the originating Medium article.

## [2026-05-31] lint | post-ingest health check
- Clean: no orphans, no index drift, no sub-100-word stubs, no concept-type frontmatter drift.
- Fixed (broken links): un-linked `[[frameworks/aider|codex|cursor|opencode]]` in [[claude-code]] "Comparable to" (now plain text — no pages yet); un-linked `[[mcp]]` in [[anthropic]] (plain text + pointer). Historical `[[mcp]]` in this log left as-is (append-only).
- Fixed (stale claim): [[anthropic]] updated Claude 4.7 → Opus 4.8 (now-latest); noted Opus 4.8 dynamic workflows (hundreds of parallel subagents) citing [[sources/deep-research-agentic-se-2026]].
- Fixed (frontmatter): removed empty `url:` key from [[sources/deep-research-agentic-se-2026]].
- Still open (content, deferred): [[anthropic]] remains a self-declared stub (179w); MCP page still wanted (highest-value next ingest); vendor orgs/frameworks (OpenAI/Codex, GitHub/Copilot, Google, Microsoft, AWS, Kiro, Thoughtworks SPDD) deferred per user steer; "dynamic workflows" candidate capability page.
