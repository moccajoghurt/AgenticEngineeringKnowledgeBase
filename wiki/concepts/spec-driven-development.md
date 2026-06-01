---
type: concept
name: Spec-Driven Development
aliases: [SDD, Spec-Driven Development, SPDD, Structured Prompt-Driven Development, Intent-Driven Development]
status: emerging
first_seen: 2026
tags: [specs, prompts, intent, requirements, methodology]
sources:
  - [[sources/deep-research-agentic-se-2026]]
---

# Spec-Driven Development

## One-liner
Make the *specification* — requirements, design intent, constraints, task breakdown — a first-class, version-controlled delivery artifact, so the agent resolves work from durable intent rather than from a transient chat. When reality diverges from code, **fix the spec first**.

## Why it emerged
Chat-only "vibe coding" failed at scale: models are strong at pattern completion but weak at mind-reading. Teams responded by writing richer specs and versioning them in the repo. Two 2026 formulations:

- **Thoughtworks — Structured Prompt-Driven Development (SPDD)**: prompts become first-class, version-controlled artifacts containing requirements, design intent, constraints, and task breakdowns. If reality diverges from code, "fix the prompt first" so intent and implementation don't drift apart.
- **IBM — Spec-Driven Development**: code generation is now easy; without a clear specification, context drift, fragmentation, and expensive prompting loops accelerate technical debt. The spec is the debt-control mechanism.

## The intent-driven extension
The aspirational frontier (Kapil Viren Ahuja's Medium series) pushes past static specs toward **intent-driven development**: the system resolves the work from an intent *definition + description + key constraints* rather than from a rigid playbook. The argument: a spec can be internally consistent yet strategically wrong, and one upstream change can blow up downstream assumptions — so encode *intent and boundaries*, not a frozen step list.

> [!note] Lens, not standard
> The 2026 report ([[sources/deep-research-agentic-se-2026]]) is explicit that there is **no settled "intent file" standard**. Treat intent-driven development as a helpful *design lens*. In practice intent is expressed across several artifacts (durable guidance, specs, prompt files, steering files), not one canonical file. See [[agent-instruction-files]].

## Spec vs. intent vs. agent flow
The distinction that matters operationally (see [[2026-agentic-engineering-operating-model]]):

- **Intent** — what good looks like (durable, stable). Lives in [[agent-instruction-files]].
- **Spec / plan** — a concrete change or experiment (per-task). The SDD artifact.
- **Agent flow** — who does what and when (execution). Lives in workflows/automation.

A spec is downstream of intent and upstream of execution. The report's rule: *almost always write intent; often write a spec; sometimes encode an agent flow.*

## When to use
- Any change where the model could plausibly produce something internally consistent but wrong — i.e., where alignment, not code, is the bottleneck.
- Bounded hypotheses (a retrieval tweak, routing rule, citation policy) where a spec + one implementer + a reliable eval pass beats an open-ended loop.

## Sharp edges
- **Spec rot** — same failure mode as [[claude-md]] drift. Specs accumulate, contradict, go stale.
- **Strategically-wrong specs** — internal consistency ≠ correctness. This is the gap intent-driven development tries to close, and why human problem-definition stays load-bearing.
- **Over-specification** — a frozen playbook removes the model's room to plan; for solo-reliable tasks it's overhead.

## Related
- [[agent-instruction-files]] — where durable intent lives across vendors.
- [[2026-agentic-engineering-operating-model]] — the layer stack that situates specs between intent and execution.
- [[delegation-over-guidance]] — the brief (goal/constraints/acceptance criteria) is a lightweight spec.
- [[generator-evaluator]] — the "sprint contract" is a spec negotiated between generator and evaluator before code is written.

## Sources
- [[sources/deep-research-agentic-se-2026]] — Thoughtworks SPDD, IBM SDD, Ahuja's intent-driven series.
