---
type: pattern
name: Scheduled Agents
aliases: [Cron Agents, Routines, Recurring Agents]
status: established
first_seen: 2026
tags: [automation, cron, long-running, claude-code]
sources:
  - [[sources/howborisusesclaudecode]]
---

# Scheduled Agents

## One-liner
Run an agent on a schedule (cron) or in response to an event (GitHub webhook, API POST), so workflows execute without an operator present.

## Three tiers, escalating
In [[claude-code]] specifically:

| Tier | Command | Where it runs | Lifetime | Triggers |
|---|---|---|---|---|
| **Local recurring** | `/loop [interval] [prompt-or-skill]` | Operator's machine | Up to 3 days | Time interval |
| **Cloud recurring** | `/schedule` | Anthropic infra | Indefinite | Cron expression |
| **Event-driven cloud** | Routines | Anthropic infra | Indefinite | Cron, GitHub events, API webhook |

Routines are the production tier: configure once (prompt, repo, connectors), get a webhook URL, trigger from anywhere — alerts, deploys, internal tools.

## Boris's standing schedule (verbatim)
```
/loop 5m  /babysit            # auto-address code review, auto-rebase, shepherd PRs
/loop 30m /slack-feedback     # auto-PR Slack feedback every 30 mins
/loop     /post-merge-sweeper # chase missed code review comments
/loop 1h  /pr-pruner          # close stale and unnecessary PRs
```

## When to use
- Repeating maintenance that doesn't need human judgment per run (PR babysitting, doc updates, on-call triage).
- Workflows that need to fire when the operator isn't at the keyboard.
- Cross-system glue: alert → triage → Slack message → optional PR.

## When to avoid
- One-off tasks — use a regular agent session.
- Workflows requiring fresh human judgment each run (most "creative" work).
- Cost-sensitive scenarios — scheduled agents quietly burn tokens; budget them.

## Triggers (Routines)
- **Schedule**: cron expression.
- **GitHub event**: PR opened/merged, release published, issue opened.
- **API**: POST to a per-routine webhook URL with a token. Each routine has its own endpoint, so external systems (alerting, deploy hooks, internal tools) can fan in.

## Connectors (Routines)
GitHub, Linear out of the box; extensible. The routine sees the connector's state as context.

## Combined with other patterns
- **Verification**: scheduled agents are exactly where [[verification-feedback-loop]] matters most — no human will catch a bad output.
- **Ralph loop**: `/goal` inside a `/loop` means each scheduled run terminates only when its condition is met.
- **Fan-out**: a single scheduled trigger can spawn a `/batch` of worktree agents — this is the "thousands of agents at night" mechanism.

## Critique / failure modes
- **Silent failure**: if the agent stops working but the schedule keeps firing, you may not notice. Pair with notifications (Slack via MCP, Stop hook).
- **Stale prompts**: a `/loop` from three days ago may run against a repo that's drifted. Schedule should be idempotent or check assumptions first.
- **Permission decay**: a session-allowed permission doesn't persist across scheduled runs — bake permissions into `.claude/settings.json`.

## Implementations
- [[claude-code]] — `/loop`, `/schedule`, Routines.
- Generic: any agent framework + a host-OS scheduler (cron, systemd timers, GitHub Actions schedules).

## Sources
- [[sources/howborisusesclaudecode]] — Chapter 6 Tip 1 (`/loop`), Chapter 8 Tip 2 (`/schedule`), Chapter 10 Tip 1 (Routines), Chapter 9 Tip 3 (Boris's loops).
