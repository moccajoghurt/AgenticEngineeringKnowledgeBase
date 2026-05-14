---
type: framework
name: Claude Code
vendor: Anthropic
language: [typescript, python]
license: proprietary
status: active
first_seen: 2024
tags: [agent-cli, coding-agent, terminal, mcp]
sources:
  - [[sources/howborisusesclaudecode]]
---

# Claude Code

## What it is
Anthropic's terminal-first coding agent. CLI plus Desktop app plus IDE extensions (VS Code, JetBrains), iOS/Android mobile app, and a web app at claude.ai/code. Pitched as the way Anthropic engineers themselves ship code.

## Mental model
A single agent loop (read → think → tool-call → observe → repeat) with:

- **A working directory** as primary context — files, git status, build/test output.
- **Slash commands** as user-defined shortcuts and skills, checked into `.claude/commands/`.
- **Subagents** as personas with their own system prompt and tool allowlist, checked into `.claude/agents/`. See [[subagents]].
- **Hooks** as deterministic lifecycle interceptors. See [[hooks]].
- **MCP servers** as the standard plumbing for external tools (Slack, Sentry, BigQuery, GitHub).
- **CLAUDE.md** as the persistent rule file. See [[claude-md]].

Permission model is layered: an allowlist/denylist in `.claude/settings.json` for safe commands; **auto mode** (classifier-mediated decisions); `/sandbox` (file + network isolation). See [[auto-mode]].

## Strengths
- **Built-in parallelism**: native git-worktree support (`claude --worktree`, `claude -w`, `--tmux`); Agent View as a fleet control plane. See [[parallel-worktree-fanout]].
- **Long-running execution**: `/loop` (local cron, up to 3 days), `/schedule` and Routines (cloud cron + GitHub events + webhooks). See [[scheduled-agents]].
- **Self-completion primitives**: `/goal` (Ralph loop built in, see [[ralph-loop]]), Stop hook, auto mode.
- **Verification-first**: Chrome extension, Desktop auto-start of web servers, end-to-end test agents (`verify-app`). See [[verification-feedback-loop]].
- **Customization surface**: 37 settings + 84 env vars, customizable keybindings, output styles, spinner verbs, statusline.
- **First-class MCP**: Slack, Sentry, BigQuery, GitHub, iMessage, Chrome — all production-quality integrations.
- **Context-window management**: 1M token model, `CLAUDE_CODE_AUTO_COMPACT_WINDOW` env var, `/rewind`, `/compact <hint>`, `/clear`, `/branch`, `--fork-session`. See [[context-compaction]].

## Weaknesses / sharp edges
- Heavy investment in custom config (`.claude/` directory, hooks, agents) — power is real but onboarding is steep.
- Sandboxing is macOS/Linux only as of v2.1.x; Windows support "coming soon."
- `/loop` is laptop-bound (max 3 days); only `/schedule` and Routines survive a closed lid.
- 1M context window invites use up to its limit, but context rot starts ~300–400k tokens — operators must opt into earlier auto-compact.
- Designed around git; non-git VCS (Mercurial, Perforce, SVN, jj) requires custom `WorktreeCreate/Remove` hooks.

## Patterns it makes easy
- [[parallel-worktree-fanout]] — multiple agents on isolated worktrees.
- [[ralph-loop]] — `/goal` + auto mode + Stop hook for autonomous completion.
- [[scheduled-agents]] — `/loop`, `/schedule`, Routines.
- [[delegation-over-guidance]] — plan mode → one-shot execution.

## Key features (cheat sheet)

### Modes
- **Plan mode** (shift+tab once): iterate on a plan before executing.
- **Auto mode** (shift+tab twice): classifier-mediated permissions, see [[auto-mode]].
- **Focus mode** (`/focus`): hide intermediate tool output, show only final result.

### Slash commands seen in the wild
`/plan` · `/commit-push-pr` · `/simplify` · `/batch` · `/loop` · `/schedule` · `/goal` · `/go` · `/btw` · `/rewind` · `/compact` · `/clear` · `/focus` · `/memory` · `/dream` · `/voice` · `/effort` · `/permissions` · `/sandbox` · `/statusline` · `/keybindings` · `/terminal-setup` · `/vim` · `/config` · `/plugin` · `/install-github-action` · `/agents` · `/color` · `/branch` · `/rename` · `/add-dir` · `/fewer-permission-prompts` · `/teleport` · `/remote-control`.

### Built-in subagents
`code-simplifier`, `verify-app`, `code-architect`, `build-validator`, `oncall-guide`, `sentry-errors`.

### Hook events
`SessionStart`, `PreToolUse`, `PostToolUse`, `PermissionRequest`, `Stop`, `PostCompact`, `WorktreeCreate`, `WorktreeRemove`. See [[hooks]].

### MCP integrations Boris uses
Slack, Sentry, BigQuery (via `bq` CLI), GitHub Action (`/install-github-action`), Chrome extension, iMessage plugin.

### Useful CLI flags
`--worktree` / `-w`, `--tmux`, `--teleport`, `--name`, `--add-dir`, `--agent`, `--bare`, `--resume`, `--fork-session`, `--enable-auto-mode`, `--permission-mode=dontAsk`, `-p` (non-interactive).

## Comparable to
[[frameworks/aider]], [[frameworks/codex]], [[frameworks/cursor]] (less direct), [[frameworks/opencode]] — to be ingested.

## Sources
- [[sources/howborisusesclaudecode]] — primary digest of usage patterns.
- Anthropic Claude Code docs (code.claude.com/docs).
