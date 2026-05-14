---
type: pattern
name: Parallel Worktree Fan-Out
aliases: [Worktree Parallelism, Multi-Worktree Agents]
status: established
first_seen: 2025
tags: [parallelism, orchestration, git, claude-code]
sources:
  - [[sources/howborisusesclaudecode]]
---

# Parallel Worktree Fan-Out

## One-liner
Run N agents concurrently against the same repository, each in its own isolated git worktree, so their edits cannot conflict — then merge results back via PRs.

## How it works
- One git repo, N **worktrees** under `.claude/worktrees/<name>` (or anywhere), each on its own branch.
- Each worktree gets its own agent session. With [[claude-code]]: `claude --worktree <name>` (or `-w`); optionally `--tmux` to launch in its own tmux session.
- Each agent runs the same prompt — or different slices of a batched job — and proposes a PR.
- A control plane (Agent View, `claude agents`) groups sessions by status (needs input / working / completed) so the operator can supervise the fleet at a glance.

Pseudo-shell:
```
git worktree add .claude/worktrees/migrate-1 origin/main
git worktree add .claude/worktrees/migrate-2 origin/main
git worktree add .claude/worktrees/migrate-3 origin/main

cd .claude/worktrees/migrate-1 && claude --name migrate-1 &
cd .claude/worktrees/migrate-2 && claude --name migrate-2 &
cd .claude/worktrees/migrate-3 && claude --name migrate-3 &

claude agents   # fleet view
```

In Claude Code, **`/batch`** packages this: it interviews the user on the migration plan, then fans out the work to "dozens, hundreds, or thousands" of worktree-isolated agents, each testing and PR-ing independently.

## When to use
- Independent or shard-able work: cross-file migrations, codemods, mass refactors, doc generation, multi-feature sprints.
- Tasks where verification is local (each shard runs its own tests).
- "Try several approaches" — fan out the same prompt across worktrees and keep the best PR.

## When to avoid
- Highly coupled changes where every agent touches the same file → merge conflicts dominate.
- Tasks needing shared state — multi-agent communication is possible via MCP/Slack but it's not free.
- Single-shot tasks where one fast agent finishes before fan-out overhead pays off.

## Variants & extensions
- **Without worktrees**: Boris's original "5 tabs, 5 separate checkouts" pattern. Worktrees superseded it for the Claude Code team.
- **With subagent isolation**: a subagent's frontmatter can set `isolation: worktree` so it always runs isolated when invoked. See [[subagents]].
- **Non-git VCS**: define `WorktreeCreate`/`WorktreeRemove` hooks (e.g., jj, Mercurial, Perforce). See [[hooks]].
- **With auto mode**: pairs naturally — fan-out becomes useless if the operator has to approve permissions in each session, so [[auto-mode]] is a prerequisite for serious fan-out.
- **With `/goal`**: each fanned-out agent gets a completion condition so it knows when it's done. See [[ralph-loop]].

## Implementations
- [[claude-code]] — native `--worktree` flag, Desktop checkbox, Agent View control plane, `/batch` skill.

## Critique / failure modes
- **Coordination tax**: PRs land in some order, later PRs need rebase. For large fan-out (>10 agents), an operator needs to design the work so PRs are mostly independent.
- **Shared resources**: tests that hit a shared database/test environment serialize the fan-out and reintroduce flakiness.
- **Review bottleneck**: generating 30 PRs in an hour doesn't help if a human still has to review 30 PRs. Code-review subagents partially mitigate this.

## Sources
- [[sources/howborisusesclaudecode]] — Chapters 1, 2, 4, 9, 12.
