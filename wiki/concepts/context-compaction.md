---
type: concept
name: Context Compaction
aliases: [Context Management, Context Rot, Compaction]
status: established
first_seen: 2024
tags: [context-engineering, memory, prompting]
sources:
  - [[sources/howborisusesclaudecode]]
---

# Context Compaction

## One-liner
As an agent's conversation grows, model performance degrades ("context rot") well before the hard context limit. Compaction is the family of techniques that summarize, prune, or restart the conversation to keep the working window sharp.

## The rot zone
On a 1M-token model, context rot kicks in around **300–400k tokens** (per Thariq's recommendation in the source). Performance doesn't fall off a cliff at the limit — it degrades smoothly from somewhere in the middle. The practical implication: lower your auto-compact threshold below the rot zone.

In [[claude-code]]:
```
CLAUDE_CODE_AUTO_COMPACT_WINDOW=400000 claude
```

Forces compaction at 400k tokens instead of waiting until the 1M limit — your model stays sharp.

## Three primitives
Three operator tools, ranked by precision:

### 1. `/rewind` — drop the dead branch
- Double-tap Esc, or `/rewind`.
- Jumps back to a previous message, drops everything after.
- Use when the agent went down a wrong path and you want to retry with what you learned, *without* leaving the failed attempt in context.

Math (from the source):
- **Correcting**: context = file reads + failed attempt + correction + fix.
- **Rewinding**: context = file reads + one informed prompt + fix.

`/rewind` is the single biggest context-management habit. The source calls it the signal of mature usage.

### 2. `/compact <hint>` — lossy LLM summary
- Claude summarizes the conversation; the summary replaces the history.
- Cheap, keeps momentum. Details get fuzzy — the model decides what mattered.
- **Steer it with a hint**: `/compact focus on the auth refactor, drop the test debugging`.
- For very long sessions, ask "summarize from here" before rewinding — a handoff message from future-Claude to past-Claude.

### 3. `/clear` — hand-written brief, start fresh
- You write down what matters ("refactoring auth middleware, constraint X, files A and B, ruled out approach Y") and start a new session.
- More work but the context is exactly what you decided. No model judgment involved.

**Rule of thumb** (from the source): genuinely new task → `/clear`. Related task that still needs some context → `/compact` with a hint.

## Auto-compact
When the threshold fires, Claude compacts automatically. Two failure modes:

- **Bad-compact risk**: auto-compact triggers mid-task and summarizes the wrong things. Pre-empt with a manual `/compact <hint>` before you hit the threshold.
- **`PostCompact` hook**: re-inject critical instructions after a compaction. Useful for rules that compaction tends to drop.

## Forking
`/branch` (or `claude --resume <id> --fork-session`) forks a conversation: a branched session you can experiment in without dirtying the original.

## When operator instinct matters
The model can't tell which earlier messages are still load-bearing. The operator knows which file reads were dead ends, which corrections were noise, which approach is locked in. Compaction is one of the few places where the human's judgment beats the model's — use the primitives accordingly.

## Related
- [[auto-memory]] — durable cross-session storage; `/dream` is the cross-session sibling of `/compact`.
- [[claude-md]] — durable rules; the persistent layer beneath the volatile session context.
- [[hooks]] — `PostCompact` to recover from bad compactions.

## Sources
- [[sources/howborisusesclaudecode]] — Chapter 10 Tips 2–4 (rewind, compact vs clear, auto-compact threshold), Chapter 7 Tip 8 (`PostCompact`).
