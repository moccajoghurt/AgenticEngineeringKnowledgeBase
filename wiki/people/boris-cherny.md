---
type: person
name: Boris Cherny
role: Head of Claude Code
org: Anthropic
tags: [claude-code, anthropic]
sources:
  - [[sources/howborisusesclaudecode]]
---

# Boris Cherny

## Role
Creator and Head of [[claude-code]] at [[anthropic]]. Public-facing voice for the product.

## Why he matters here
His personal workflow has become the canonical reference for "how to actually use a frontier coding agent in 2026" — heavily mimicked across teams. He claims **20–30 PRs/day** as a personal output, attributing the leverage to:

1. **Parallel sessions via git worktrees** (the "5 tabs" pattern, now productized as Agent View).
2. **Plan mode → one-shot implementation** — invest in the plan, let the model execute.
3. **A shared `CLAUDE.md`** in every repo, edited whenever the model misbehaves.
4. **Verification feedback loops** — Chrome extension for web work, end-to-end tests for backend, "the single most important tip."
5. **Voice input** — most of his coding is dictated, not typed.

He runs **dozens of Claude Code sessions concurrently** (per howborisusesclaudecode.com) and has stated in interviews that he uses up to **a few thousand sub-agent invocations overnight** via scheduled and batched workflows — the headline number that pulled this wiki together. The mechanism: `/batch` fans out to dozens/hundreds/thousands of worktree-isolated agents; `/loop` and `/schedule` cycle nightly tasks; Routines handle event-driven and cloud-side execution.

## Notable opinions
- **Opus over Sonnet, always.** "Less steering + better tool use = faster overall results, even with a larger model." Uses Opus 4.7 at `xhigh` effort by default, `max` for hardest debugging.
- **Verification is the lever**: 2–3× output quality when Claude can close its own feedback loop.
- **Delegate, don't pair-program** (echoed by Cat Wu for Opus 4.7).
- **Rewind, don't correct**: correcting pollutes context with the failed attempt; rewinding keeps the window clean.
- **Worktrees over checkouts** for parallel work — the Claude Code team consensus.

## Contributions to the agentic-engineering vocabulary
Largely via Claude Code's product surface: `/loop`, `/schedule`, `/goal` (Ralph), `/batch`, `/simplify`, `/go`, `/btw`, `/rewind`, `/compact`, `/teleport`, `/dream`, `/focus`, `/voice`, Agent View, auto mode, auto-memory.

## Sources
- [[sources/howborisusesclaudecode]] — community-curated digest of his workflow.
- Interviews: Pragmatic Engineer, AOL/Business Insider, VentureBeat, InfoQ, BigGo Finance (Training Data podcast).
