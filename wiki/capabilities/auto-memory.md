---
type: capability
name: Auto-Memory
aliases: [Agent Memory, /memory, /dream]
status: emerging
first_seen: 2026
tags: [memory, persistence, claude-code]
sources:
  - [[sources/howborisusesclaudecode]]
---

# Auto-Memory

## One-liner
An agent-managed memory system that saves preferences, corrections, and patterns across sessions automatically, with a periodic "dream" pass that consolidates and prunes — the auto-managed sibling of a hand-edited [[claude-md]].

## How it works (Claude Code)
Two storage scopes:

- **User memory** → `~/.claude/CLAUDE.md`
- **Project memory** → `<repo>/CLAUDE.md`

Commands:

- **`/memory`** — view and configure.
- **`/dream`** — manually trigger a consolidation pass.

When auto-memory is enabled, Claude appends preferences, corrections, and recurring patterns to the appropriate scope as they emerge, without the operator having to write to `CLAUDE.md` by hand. The "auto" is the writing — the file is still just markdown.

## Auto-dream
Memory accumulates and gets messy: outdated assumptions, overlapping notes, low-signal entries. **Auto-dream** is a subagent that periodically:

- Reviews past sessions.
- Keeps what matters.
- Removes what doesn't.
- Merges insights into a cleaner structured form.

The naming intentionally maps to REM-sleep consolidation: short-term scratchpad → long-term storage. It's a maintenance job, run on schedule or on demand.

## When this beats a hand-edited rule file
- Operators who don't want to maintain `CLAUDE.md` manually.
- Teams where the rules surface (corrections, preferences) outstrips human authorship bandwidth.
- New projects where the rules aren't yet clear — let the model accumulate them.

## When a hand-edited file is still better
- Hard rules that must not be overwritten ("never use enums") — codify these explicitly.
- Compliance / audit contexts — you want every rule to have an author.
- Small or short-lived projects — overhead beats benefit.

## Hybrid usage
A common shape: hand-write the load-bearing hard rules in `CLAUDE.md`, let auto-memory accumulate the soft preferences, and run `/dream` weekly to consolidate. Two files, two scopes, one source of truth per layer.

## Sharp edges
- **Drift**: auto-memory can capture context-specific quirks as universal rules. `/dream` partially fixes this; manual review is the backup.
- **Token cost**: long memory files load every session. Periodic pruning is essential.
- **Surprise**: changes you didn't write appear in your `CLAUDE.md`. Check `git diff` on the memory file before commits.

## Related
- [[claude-md]] — the underlying file format; hand-edited sibling.
- [[context-compaction]] — within-session sibling (compaction vs. cross-session memory).
- [[hooks]] — `SessionStart` can load arbitrary memory sources beyond `CLAUDE.md`.

## Implementations
- [[claude-code]] — native, via `/memory` and `/dream`.
- Conceptual parallels in MemGPT, Letta, Mem0, and other memory frameworks (to be ingested).

## Sources
- [[sources/howborisusesclaudecode]] — Chapter 8 Tip 4 (auto-memory + auto-dream).
