---
type: concept
name: Agentic Developer Experience
aliases: [ADX, Mission Control for Agents]
status: emerging
first_seen: 2026
tags: [adx, governance, delegation, dx, control-plane]
sources:
  - [[sources/deep-research-agentic-se-2026]]
---

# Agentic Developer Experience (ADX)

## One-liner
The runtime and governance layer for **delegation** — "mission control for software agents," not a nicer chat box. ADX is what lets a developer hand work to autonomous agents and stay in control of context, capability, safety, and visibility.

## The four pillars
Across vendors, a real ADX gives the developer four things:

1. **Context that lasts** — `CLAUDE.md`, `AGENTS.md`, `copilot-instructions.md`, steering files, Markdown context files. See [[agent-instruction-files]].
2. **Capabilities that can be reused** — skills, custom agents, [[subagents]], MCP tool access.
3. **Control surfaces** for the human — plan approval, approval policies, sandboxing, network/firewall restrictions, human-in-the-loop checkpoints.
4. **Operational visibility** — background sessions, logs, telemetry, audit trails, worktree isolation, PR-based outputs.

## Why governance is the core, not a bolt-on
Autonomous systems genuinely burn budget and drift, so the control surfaces are load-bearing:

- **OpenAI Codex** defaults to network-off, runs in sandboxes, uses approval policies to decide when the agent must stop and ask.
- **Google agent mode** asks approval for mutating tool use and supports plan review before execution.
- **GitHub cloud agent** runs self-review plus security scanning while it works.
- **Microsoft Agent Framework** bakes checkpointing and human-in-the-loop support into workflow orchestration.

The shared mental model: **mission control for software agents**, not "AI inside the IDE."

## Relationship to the operating model
ADX is the *runtime* that operationalizes the [[2026-agentic-engineering-operating-model|six-layer operating model]]. The layers describe what artifacts exist; ADX describes the controls and visibility that make delegating across them safe. It is the surface that makes [[delegation-over-guidance]] possible at scale — delegation without control surfaces is just hope.

## The recurring component list
Repo-level guidance files · explicit plans · approvals before risky actions · tool permissions · sandboxing · isolated worktrees/environments · background sessions · agent skills · specialized subagents · hooks · MCP connectivity · review loops · security scanning · session visibility. The near-identical list across vendors is itself the evidence that ADX is consolidating into a recognizable category.

## Related
- [[2026-agentic-engineering-operating-model]] — the artifact stack ADX governs.
- [[agent-instruction-files]] — pillar 1 (context that lasts).
- [[subagents]] — pillar 2 (reusable capability).
- [[auto-mode]] — a control surface: classifier-mediated permissions.
- [[hooks]] — programmable control/visibility on the agent lifecycle.
- [[scheduled-agents]] — background/scheduled execution as an ADX surface.

## Sources
- [[sources/deep-research-agentic-se-2026]] — ADX as delegation runtime + governance; per-vendor control surfaces.
