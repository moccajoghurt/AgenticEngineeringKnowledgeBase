---
type: concept
name: CLAUDE.md
aliases: [Rule File, Agent Rules File, Compounding Engineering]
status: established
first_seen: 2024
tags: [memory, prompting, claude-code, rules]
sources:
  - [[sources/howborisusesclaudecode]]
  - [[sources/deep-research-agentic-se-2026]]
---

# CLAUDE.md

## One-liner
A markdown rule file checked into the repo, loaded automatically into every agent session, edited whenever the agent misbehaves — the durable mechanism for accreted team-specific knowledge about how the agent should work in this codebase.

## How it works
[[claude-code]] auto-loads any `CLAUDE.md` it finds along the path from the working directory up to the user home dir, layered. Three common scopes:

- `~/.claude/CLAUDE.md` — personal preferences (e.g., "use vim mode").
- `<repo>/CLAUDE.md` — team-shared rules checked into git.
- `<repo>/<subdir>/CLAUDE.md` — folder-scoped overrides.

The content is just markdown. It typically contains:

- **Hard rules**: "always use `bun`, never `npm`"; "prefer `type` over `interface`; never use `enum`."
- **Workflow steps**: typecheck → test → lint → PR prep, with the exact commands.
- **Conventions**: file structure, naming, what to import from where.
- **Anti-patterns**: things the team has seen the model do wrong, codified so it doesn't repeat.

## The compounding-engineering practice
Boris's team's rule: *"Anytime we see Claude do something incorrectly we add it to the CLAUDE.md, so Claude knows not to do it next time."*

Two enabling mechanisms:

1. **Inline self-correction**: after fixing a mistake, append "Update your CLAUDE.md so you don't make that mistake again" to the prompt. The model is "eerily good at writing rules for itself" (per the source).
2. **`@.claude` in PR review**: tag the bot in a PR comment with a learning, and the Claude Code GitHub Action commits the update to `CLAUDE.md` as part of the PR. Install with `/install-github-action`. Boris calls this their version of *Compounding Engineering* (Dan Shipper's coinage).

Net effect: a rule file that monotonically improves as the team uses the agent. The model's mistake rate measurably drops over time.

## When to use
- Any non-trivial codebase touched by the agent more than a few times.
- Teams where multiple people share an agent setup — `CLAUDE.md` in git is how you broadcast learnings.

## When *not* to use
- One-off scripts; ephemeral environments. The overhead doesn't pay off.

## Sharp edges
- **Drift**: rules accumulate, contradict each other, go stale. Boris recommends "ruthlessly edit your `CLAUDE.md` over time." Periodic cleanup is a real task. Auto-memory + `/dream` (see [[auto-memory]]) attempts to automate this.
- **Token cost**: every session loads it. Keep it tight. The site shows Boris's at ~4k tokens for the project file plus ~76 tokens for personal — that's a reasonable ceiling.
- **Single canonical place**: don't sprinkle rules across slash commands, hooks, *and* `CLAUDE.md`. One source of truth or it rots.

## Related
- [[auto-memory]] — Claude's own memory subsystem; the auto-managed sibling.
- [[hooks]] — `SessionStart` hooks can dynamically inject context per session instead of (or alongside) the static file.
- [[delegation-over-guidance]] — full briefs at request time; `CLAUDE.md` captures the durable, project-level part of that brief.

## Implementations
- [[claude-code]] — native.
- Many other coding agents have an equivalent (`AGENTS.md`, `copilot-instructions.md`, Kiro steering files, `.cursorrules`, `.aiderrules`, etc.). `CLAUDE.md` is one instance of the cross-vendor [[agent-instruction-files]] family — the pattern generalizes; the name is Claude-specific.

## Sources
- [[sources/howborisusesclaudecode]] — Chapter 1 Tips 4–5, Chapter 2 Tip 3.
