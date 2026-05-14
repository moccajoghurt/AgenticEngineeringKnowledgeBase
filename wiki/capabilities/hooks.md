---
type: capability
name: Hooks
aliases: [Lifecycle Hooks, Agent Hooks]
status: established
first_seen: 2025
tags: [determinism, automation, claude-code]
sources:
  - [[sources/howborisusesclaudecode]]
---

# Hooks

## One-liner
Shell-command interceptors fired on specific events in an agent's lifecycle, giving operators deterministic control over an otherwise probabilistic system.

## Why hooks
The agent is non-deterministic. Hooks let you bolt deterministic logic onto its lifecycle: run a formatter after every edit, route permission requests to Slack, refuse to stop until tests pass, log every bash command, re-inject critical context after compaction. Anything you can do in a shell, you can do at the right moment in the agent's loop.

## Event surface (Claude Code)

| Event | Fires when | Typical use |
|---|---|---|
| **`SessionStart`** | At the start of a session | Dynamically load context, set env vars, validate environment |
| **`PreToolUse`** | Before any tool call | Log commands, validate args, block dangerous calls |
| **`PostToolUse`** | After any tool call (filtered by `matcher`) | Auto-format on `Write|Edit`, lint, smoke tests |
| **`PermissionRequest`** | When the agent asks for permission | Route to Slack/WhatsApp, send to a stronger model for triage, auto-approve safe patterns |
| **`Stop`** | When the agent tries to end its turn | Run verification; if not done, send it back. Foundation of [[ralph-loop]]. |
| **`PostCompact`** | After context compaction | Re-inject load-bearing instructions that compaction tends to drop |
| **`WorktreeCreate`** | When a worktree is created | Bridge to non-git VCS (jj, Mercurial, Perforce, SVN) |
| **`WorktreeRemove`** | When a worktree is removed | Cleanup for the same |

## Shape (settings.json)
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "command",
        "command": "bun run format || true"
      }]
    }]
  }
}
```

The hook gets the event payload on stdin (e.g., for `WorktreeCreate`: a JSON blob with `name` and `worktree_path`). Use `jq` or similar to extract fields.

Example `WorktreeCreate` for jj:
```json
{
  "command": "jj workspace add \"$(cat /dev/stdin | jq -r '.name')\""
}
```

## Patterns

### Determinism over reliability
Where reliability matters more than convenience (security scans, lint enforcement, test gating), prefer a hook over a `CLAUDE.md` rule. The model can ignore rules; a hook is shell code that *runs*.

### Routing decisions to humans / other models
`PermissionRequest` can fire a Slack message and wait for a human's response. Or POST to an Opus 4.7 endpoint to triage whether a call is safe. Lets you scale to many parallel sessions without one operator at the wheel.

### Self-completion gates
`Stop` hook runs your test suite. If it fails, the hook tells the agent to keep going — same shape as `/goal`, but programmatic. See [[ralph-loop]].

### Re-injection after compaction
`PostCompact` reads from a known file (`AGENTS.md`, a `priority.md`, etc.) and re-attaches it as a system reminder. Solves the "compaction dropped the rule I really needed" failure.

## When *not* to use hooks
- One-shot needs — just prompt the model.
- Things better expressed as `.claude/settings.json` permission allowlists (faster than a `PreToolUse` deny).
- Logic that depends on rich model context — hooks are shell-level; they don't see the conversation.

## Sharp edges
- Hooks run on every relevant event. A slow hook turns into latency on every tool call.
- `Stop` hooks can create unintentional infinite loops if the gate never passes. Always cap iterations.
- Hooks fire in agent-process context; secrets leak if you echo them.

## Related
- [[claude-md]] — soft rules; hooks are the hard layer beneath.
- [[ralph-loop]] — `Stop` hook as a Ralph implementation.
- [[auto-mode]] — classifier-based permission decisions; `PermissionRequest` hooks let you route the harder cases.
- [[context-compaction]] — `PostCompact` recovers from bad compactions.

## Implementations
- [[claude-code]] — `~/.claude/settings.json` and per-project `.claude/settings.json`.

## Sources
- [[sources/howborisusesclaudecode]] — Chapter 1 Tip 9, Chapter 3 Tip 9, Chapter 4 Tip 5, Chapter 7 Tip 8, Chapter 9 Tip 4.
