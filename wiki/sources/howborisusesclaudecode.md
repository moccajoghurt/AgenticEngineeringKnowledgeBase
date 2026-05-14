---
type: source
title: "How Boris Uses Claude Code"
authors: [Carolina Cherry]
org: community
published: 2026-01
ingested: 2026-05-14
source_kind: docs
source_path: raw/howborisusesclaudecode-com.md
url: https://howborisusesclaudecode.com/
tags: [claude-code, anthropic, workflow, parallel-agents, worktrees, slash-commands, hooks, mcp]
---

# How Boris Uses Claude Code — howborisusesclaudecode.com

## TL;DR
A community-curated, continuously-updated digest of how Boris Cherny (creator of Claude Code, Anthropic) actually uses the tool. 89 tips across 14 chapters covering parallelism via git worktrees, plan mode, `CLAUDE.md` as a living rule file, slash commands and subagents, hooks, MCP integrations, scheduled and event-driven agents (`/loop`, `/schedule`, Routines), the new auto-mode and Agent View control plane, and the verification-loop principle. Curated by Carolina Cherry, not official Anthropic.

## Key claims
- The single biggest productivity unlock is **running 3–5+ Claudes in parallel** via git worktrees — the whole Claude Code team prefers worktrees over checkouts.
- Boris's **#1 tip**: "Give Claude a way to verify its work. If Claude has that feedback loop, it will 2-3x the quality of the final result." See [[verification-feedback-loop]].
- A team-shared `CLAUDE.md` checked into git, updated whenever Claude misbehaves, is the durable agent-improvement mechanism. The team calls this their version of "Compounding Engineering" (Dan Shipper). See [[claude-md]].
- With Opus 4.7, the mental model shifts from **pair-programming to delegation** — write a crisp brief (goal, constraints, acceptance criteria) and walk away. See [[delegation-over-guidance]].
- Scale comes from **`/batch`** (fan out across dozens, hundreds, or thousands of worktree agents) plus **`/loop`** (recurring local, up to 3 days) plus **`/schedule`** / Routines (cloud-side cron + GitHub/API triggers). Boris's standing claim: "dozens of Claudes running at all times."
- **`/goal`** is Ralph-loop-as-first-class-primitive: a completion condition that intercepts every stop attempt; the model self-checks against the condition before exiting. See [[ralph-loop]].
- **Auto mode** routes permission decisions to a safety classifier, replacing `--dangerously-skip-permissions` and unlocking truly parallel sessions. See [[auto-mode]].
- **Context rot** kicks in around 300–400k tokens on the 1M model — Thariq recommends `CLAUDE_CODE_AUTO_COMPACT_WINDOW=400000`. Prefer **`/rewind`** to correcting in place to avoid polluting context. See [[context-compaction]].

## Patterns / concepts introduced
- [[parallel-worktree-fanout]] — Boris's "5 tabs, 5 worktrees" pattern, productized as Agent View.
- [[ralph-loop]] — `/goal` as a built-in completion-condition loop; `ralph-wiggum` plugin as the community precursor.
- [[scheduled-agents]] — `/loop`, `/schedule`, and Routines as three escalating tiers of unattended execution.
- [[claude-md]] — the rule file pattern; `@.claude` PR mentions for compounding engineering.
- [[verification-feedback-loop]] — domain-specific verification as the largest quality lever.
- [[delegation-over-guidance]] — full-context briefs over step-by-step guidance.
- [[context-compaction]] — rewind > correct; `/compact` vs `/clear`; auto-compact thresholds.
- [[subagents]] — `.claude/agents/*.md` with optional `isolation: worktree`.
- [[hooks]] — `SessionStart`, `PreToolUse`, `PostToolUse`, `Stop`, `PermissionRequest`, `PostCompact`, `WorktreeCreate/Remove`.
- [[auto-memory]] — `/memory` + `/dream` (REM-sleep–inspired consolidation).
- [[auto-mode]] — classifier-mediated permission decisions.

Framework: [[claude-code]]. Person: [[boris-cherny]]. Org: [[anthropic]].

## Quotes worth keeping
> "It's the best coding model I've ever used, and even though it's bigger & slower than Sonnet, since you have to steer it less and it's better at tool use, it is almost always faster than using a smaller model in the end." — on using Opus over Sonnet.

> "Probably the most important thing to get great results out of Claude Code — give Claude a way to verify its work. If Claude has that feedback loop, it will 2-3x the quality of the final result."

> "The model performs best if you treat it like an engineer you're delegating to, not a pair programmer you're guiding line by line." — Cat Wu on Opus 4.7.

> "Anytime we see Claude do something incorrectly we add it to the CLAUDE.md, so Claude knows not to do it next time."

> "I haven't written a line of SQL in 6+ months." — Boris, on letting Claude drive `bq`.

## Connections
- Productized the long-running-loop genre (Geoffrey Huntley's *ralph-wiggum* community plugin → built-in `/goal` skill).
- The Agent View control plane is a first-class version of the manual 3–5-worktree pattern; an early example of *control planes for agent fleets*.
- Routines (Apr 14 2026 research preview) move scheduling from "laptop-bound cron" to "cloud cron with GitHub/API triggers" — a productization of Anthropic's internal automation surface.

## Open questions
- How does the safety classifier in auto mode decide on novel commands? What's its false-negative rate?
- What's the practical ceiling on `/batch` fan-out before coordination cost (PR review, merge conflicts on shared files) overwhelms the parallelism benefit?
- Is auto-memory + auto-dream actually distinguishable from a well-tended `CLAUDE.md` over a 6-month horizon? Worth comparing.
- The site says "Boris has dozens of Claudes running at all times" but the widely-quoted "a few thousand at night" number doesn't appear here. The thousands number traces to Boris's own interviews — see [[boris-cherny]].
