# Log

Append-only record of operations on the wiki. Heading format: `## [YYYY-MM-DD] <op> | <subject>`.

`grep "^## \[" wiki/log.md | tail -20` gives a clean recent-history view.

---

## [2026-05-13] scaffold | initial wiki structure
- Created [[CLAUDE]] (schema), [[wiki/index|index]], [[wiki/log|log]], [[overview]].
- Established directory layout: `raw/{papers,articles,talks,docs,threads,assets}` and `wiki/{patterns,architectures,frameworks,concepts,capabilities,evaluation,people,orgs,sources,comparisons,syntheses,assets}`.
- Domain scope set: patterns, architectures, frameworks, capabilities, context engineering, memory, evaluation, operations, prompting — all in service of building/running LLM agents.
- Next: first ingest. Suggested seed sources in [[overview]].
