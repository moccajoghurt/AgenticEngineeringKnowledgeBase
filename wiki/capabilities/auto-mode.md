---
type: capability
name: Auto Mode
aliases: [Classifier-Mediated Permissions, Safety-Classifier Mode]
status: emerging
first_seen: 2026
tags: [safety, permissions, automation, claude-code]
sources:
  - [[sources/howborisusesclaudecode]]
---

# Auto Mode

## One-liner
A permission mode where each proposed tool call is routed to a safety classifier — safe operations auto-approve, risky ones still prompt — replacing the binary choice between approving every call and `--dangerously-skip-permissions`.

## Why it exists
Before auto mode, an operator had two bad options:

- **Approve everything by hand** — sustainable for one session, infeasible for 5 in parallel.
- **`--dangerously-skip-permissions`** — blanket bypass; one wrong tool call away from disaster.

Auto mode is the middle ground: a model-based classifier evaluates each action's risk and decides. Reading files, running tests, lints, format → auto-approve. Deleting files, force-pushing, running unknown scripts → still prompt.

## How to enable (Claude Code)
- Cycle with **shift+tab** in the CLI: `plan mode → auto mode → normal mode`.
- Or `claude --enable-auto-mode` at launch.
- Or via dropdown in Desktop / VS Code.
- Available on Max, Teams, and Enterprise plans.

## Why it unlocks scale
Auto mode is the prerequisite for serious parallelism. With permission prompts on, every session interrupts the operator — running 5 in parallel just means 5 interruptions. With auto mode, sessions truly run unattended, and the operator can keep switching focus to the next one (or just wait for the notification).

Pairs naturally with:
- [[parallel-worktree-fanout]] — fan-out is uneconomic without auto mode.
- [[delegation-over-guidance]] — delegation requires walking away, which requires no-prompt operation.
- [[scheduled-agents]] — `/loop`, `/schedule`, and Routines all need auto mode (or equivalent permission baking) because no operator is there to approve.

## Layered defense
Auto mode is one layer in a stack:

1. **Allowlist / denylist** in `.claude/settings.json` (`/permissions`, wildcard syntax).
2. **Auto mode classifier** for everything else.
3. **`PermissionRequest` hook** to route hard cases to Slack / a stronger model.
4. **Sandbox** (`/sandbox`) for file + network isolation as a hard backstop.

Use as many of these as your trust budget needs.

## Sharp edges
- **Classifier mistakes**: the model could approve something it shouldn't, or block something it should approve. Trust budgets accordingly.
- **Novel commands**: a never-before-seen command (your custom CLI, a new MCP) is evaluated cold — early sessions may get more prompts.
- **Plan-level safety**: auto mode evaluates individual actions, not plans. A sequence of innocuous-looking calls can compose into something destructive — sandboxing and the deny-list catch this.

## Operator workflow with auto mode
Standard loop Boris describes (Chapter 11 Tip 8):

1. Start Claude in auto mode with focus mode (`/focus`) on.
2. Runs autonomously, verifies its own work via `/go`.
3. Notifies you when done (Stop hook → Slack, or iTerm2 notification, or recap).
4. You review the recap and the PR.

The future is here, etc.

## Related
- [[verification-feedback-loop]] — auto mode is only safe if the agent can verify its own work.
- [[hooks]] — `PermissionRequest` for the cases the classifier punts.
- [[scheduled-agents]] — auto mode is functionally required for unattended runs.

## Implementations
- [[claude-code]] — first-class.

## Sources
- [[sources/howborisusesclaudecode]] — Chapter 8 Tip 1, Chapter 11 Tip 1.
