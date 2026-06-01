# Where Agentic Software Engineering Is Heading in 2026

The shortest defensible answer is this: the author of the WhatsApp messages is directionally right that software engineering is moving away from “write code directly” and toward “state the outcome, constrain the system, and supervise the result.” But the 2026 evidence does **not** point to one single replacement artifact called an “intent file.” Instead, the field is converging on a **stack** of artifacts and controls: durable repo guidance, plans/specs/prompts, specialized agents or skills, workflow automation, and evaluation loops. In other words, the future is **intent plus control loops**, not intent alone and not orchestration alone. citeturn16view0turn19view0turn30view1turn37view0turn22view0

## What the Medium article gets right

Kapil Viren Ahuja’s article is reacting to a real 2026 problem. In the visible excerpt, he says spec-driven development rose because chat-only “vibe coding” failed: models are strong at pattern completion but weak at “mind reading,” so teams started writing richer specs and versioning them in the repo. He then argues that this still breaks down when the spec is internally consistent but strategically wrong, or when one upstream change blows up downstream assumptions. In adjacent excerpts from the same series, he makes the stronger claim that in an intent-driven model the system should resolve the work from the intent definition, description, and key constraints rather than from a rigid playbook. citeturn1view0turn4view0turn5view0turn35search8

That thesis matches the broader 2026 shift from “prompt the model harder” to “give the system durable context and better boundaries.” Thoughtworks’ 2026 Structured Prompt-Driven Development paper explicitly argues that prompts should become first-class, version-controlled delivery artifacts containing requirements, design intent, constraints, and task breakdowns, and that if reality diverges from code, teams should “fix the prompt first” so intent and implementation do not drift apart. IBM’s 2026 explainer on spec-driven development makes the same core point from a different angle: code generation is easy now, but without a clear specification, context drift, fragmentation, and expensive prompting loops accelerate technical debt. citeturn36view0turn36view1

So the WhatsApp author is not imagining a fake trend. He is sensing a genuine one: **the bottleneck has shifted from code production to alignment, boundaries, and feedback**. Where he is slightly early is the naming. Major 2026 platforms do not yet standardize around a universal “intent file” abstraction. They standardize around several adjacent artifacts that together express intent, constraints, and execution strategy. citeturn16view0turn30view1turn37view0turn22view0

## What the 2026 tooling stack actually converged on

Current systems split the work into layers. Anthropic’s Claude Code centers durable repo guidance in `CLAUDE.md`, then adds skills, hooks, subagents, workflows, rules, and memory in the `.claude` directory; Anthropic’s own docs explicitly separate “project context and conventions” from scripts, specialized agents, and orchestration files. OpenAI’s Codex uses `AGENTS.md` for durable project guidance, then layers memories, skills, MCP, subagents, automations, and worktrees on top. GitHub Copilot separates repository instructions such as `copilot-instructions.md` or path-specific `.instructions.md` from custom agents in `.github/agents/*.agent.md`, agent skills, and prompt files. AWS Kiro separates specs, steering files, and hooks. Google’s current agent mode uses Markdown context files, tools, MCP, and plan approval, while Antigravity and Managed Agents add isolated agent environments and reusable instructions/skills. citeturn28view1turn30view0turn30view1turn21view1turn21view2turn37view0turn37view1turn22view0turn22view1turn23view0turn23view2

That means the practical 2026 pattern is not “one artifact replaces all others.” It is closer to this:

**Durable guidance** lives in repo-native Markdown and similar files.  
**Task framing** lives in plan/spec/prompt artifacts.  
**Reusable behavior** lives in skills, custom agents, and subagents.  
**Automation** lives in hooks, workflows, scheduled runs, and cloud sessions.  
**Execution state** lives in branches, worktrees, sessions, and background runs.  
**Quality control** lives in tests, evaluators, security scans, graders, and review loops. citeturn28view1turn30view1turn21view1turn29view0turn30view2turn21view0turn23view2turn26view0

This is why the WhatsApp message feels insightful: it correctly spots that plain chatting is no longer the mature layer. But the next mature layer is **not only** spec files or **only** intent files. It is a multi-layer operating model in which intent becomes durable, execution becomes delegated, and validation becomes continuous. Anthropic’s 2026 trends report says exactly that: software development is shifting from writing code to orchestrating agents that write code, while human judgment and validation remain essential. citeturn16view0

## Where long-running agent tasks belong

Your most important question was: **where do long-running agent tasks belong?** The best evidence-based answer is: **not inside the same artifact as the high-level intent**. The platforms themselves have already separated the concerns.

Anthropic’s file model places durable guidance in `CLAUDE.md`, specialized agents in `agents/*.md`, and many-agent orchestration in `workflows/*.js`. OpenAI separates `AGENTS.md` from subagents, worktrees, and scheduled automations. GitHub separates repository instructions from custom agents and from cloud-agent sessions. AWS Kiro separates specs from steering files and hooks. That design split is the strongest practical signal of where the field is going: **intent belongs in stable guidance artifacts; long-running tasks belong in workflow and execution artifacts**. citeturn28view1turn30view1turn30view2turn21view1turn21view2turn22view0turn22view1turn22view2

The long-running side of the stack has become concrete in 2026. GitHub Copilot cloud agent works independently in the background in an ephemeral GitHub Actions environment, can research, plan, change code on branches, and optionally open PRs; Copilot CLI’s `/fleet` can decompose work into parallel subagent tasks. OpenAI’s Codex app is explicitly a “command center” for parallel threads with worktree support and scheduled automations, and Codex subagents can be orchestrated in parallel. Google’s Antigravity CLI emphasizes asynchronous workflows and background orchestration, while Managed Agents in the Gemini API create persistent isolated environments. Anthropic’s latest Claude Opus 4.8 release adds dynamic workflows in Claude Code that can plan work and run hundreds of parallel subagents in a single session. citeturn21view0turn21view3turn27view1turn31view0turn31view2turn30view2turn30view3turn23view2turn23view3turn32view0

The deeper reason is harness design. Anthropic’s March 2026 engineering post shows that long-running autonomous coding improved when work was decomposed into chunks, context was handed off cleanly between sessions or managed via compaction, and the system separated the **generator** from the **evaluator**. In the full-stack version, Anthropic used a planner, generator, and evaluator; the generator and evaluator negotiated a “sprint contract” before code was written, and the evaluator used Playwright-based testing to validate UI, API, and database behavior before passing or failing the sprint. OpenAI’s February 2026 harness-engineering post reaches a parallel conclusion from another angle: engineers spend more of their effort designing environments, building feedback loops, making the app and its observability stack legible to the agent, versioning plans and knowledge in the repository, and running recurring background cleanup tasks to prevent drift. citeturn18view0turn19view0

There is also a hard practical limit. Anthropic explicitly says the evaluator is **not** always worth the cost; it is valuable when the task is beyond what the current model can do reliably on its own, but it becomes unnecessary overhead when the task falls inside the model’s reliable solo boundary. That is one of the most important 2026 findings for your “agent loop versus spec file” dilemma. The right answer depends on whether the problem is **search-heavy and uncertain** or **bounded and already mostly legible to the model**. citeturn18view0

## What software engineering is becoming

The strongest cross-source signal is that engineering is becoming more **orchestration-centric**, but not in the simplistic sense of “write clever agent flows and stop thinking about the product.” Anthropic’s 2026 report says developers now use AI in roughly 60% of their work but report being able to fully delegate only 0–20% of tasks. The same report says the primary human role is shifting toward architecture, strategic direction, quality evaluation, and problem definition, even as multi-agent systems and long-running agents expand. That is not full autonomy; it is structured collaboration. citeturn16view0

So if we answer your core question directly: **software development in 2026 is becoming more of an outcome-definition and review skill than a direct code-writing skill, and more of an orchestration skill than a prompt-writing skill — but orchestration is downstream of intent clarity, not a substitute for it.** Microsoft’s 2026 DevOps guidance argues that a good specification gives the agent business context, technical constraints, user expectations, and the definition of done; the Azure platform-engineering guidance says the platform team’s deliverable increasingly becomes “an agent that knows our context,” not a pile of templates; and Microsoft Agent Framework formalizes workflows as graph-based multi-step coordination with checkpointing and human-in-the-loop support for long-running work. citeturn25view1turn25view3turn26view0turn26view2

The .NET team’s 2026 retrospective on ten months with Copilot coding agent is especially clarifying here. They are explicit that they are **not** handing development over to AI; they are experienced engineers adding a tool while retaining full ownership. Yet they still logged 878 Copilot-agent PRs in `dotnet/runtime` over the period they studied, with AI authoring plus AI review becoming a default workflow. That is a concrete picture of where high-end engineering is heading: human-owned systems, increasingly agent-executed change sets, and much more automation in review and validation than in final accountability. citeturn25view2

This is why the WhatsApp author’s “I spend my time writing what I want and only superficially checking the output” instinct should **not** be dismissed as backward. In 2026, that instinct is often the right center of gravity. The missing piece is not “stop doing that and spend all your time on loop engineering.” The missing piece is: **make that description durable, reviewable, machine-usable, and backed by stronger validation than a superficial glance**. Thoughtworks’ SPDD, GitHub’s repo instructions and prompt files, OpenAI’s `AGENTS.md`, Anthropic’s `CLAUDE.md`, and Kiro’s steering/spec split are all different manifestations of that same move. citeturn36view0turn21view2turn37view1turn30view0turn28view0turn22view0

## What agentic developer experience really means

“Agentic Developer Experience” in 2026 is not primarily a nicer chat box. It is a runtime and governance layer for **delegation**. The recurring components across vendors are remarkably similar: repo-level guidance files, explicit plans, approvals before risky actions, tool permissions, sandboxing, isolated worktrees or environments, background sessions, agent skills, specialized subagents, hooks, external-tool connectivity through MCP, review loops, security scanning, and session visibility. citeturn20view0turn21view0turn27view0turn28view0turn29view0turn30view2turn31view0turn26view0

In practice, a real agentic DX gives the developer four things. First, it gives the agent **context that lasts**, such as `CLAUDE.md`, `AGENTS.md`, `copilot-instructions.md`, steering files, or Markdown context files. Second, it gives the agent **capabilities that can be reused**, such as skills, custom agents, subagents, and MCP tool access. Third, it gives the human **control surfaces**, such as plan approval, approval policies, sandboxing, firewall or network restrictions, and human-in-the-loop checkpoints. Fourth, it gives the team **operational visibility**, such as background sessions, logs, telemetry, audit trails, worktree isolation, and PR-based outputs. citeturn28view0turn28view1turn30view0turn30view1turn20view0turn21view0turn23view0turn32view2

The governance piece matters because autonomous systems really can burn budget or drift. OpenAI documents that Codex defaults to network-off operation, runs inside sandboxes, and uses approval policies to decide when the agent must stop and ask; Google’s agent mode asks for approval for mutating tool use and supports plan review before execution; GitHub’s cloud agent now runs self-review plus security scanning while it works; and Microsoft’s Agent Framework bakes checkpointing and human-in-the-loop support directly into workflow orchestration. In other words, 2026 ADX is best understood as **mission control for software agents**, not just “AI inside the IDE.” citeturn20view0turn23view0turn27view0turn26view0turn26view2

## What this means for a Milo-style chatbot improvement workflow

For your Milo example, the safest high-leverage default is **not** to start with an unconstrained self-improvement loop. The default should be an intent artifact that makes the outcome legible: the user problem, the hypothesis, the metric, the non-negotiable constraints, the evaluation dataset, and the stopping rule. Only after that should you decide whether the agent works in a bounded implementation mode or in an autonomous optimization loop. Anthropic’s report shows why: collaboration is already widespread, but full delegation remains limited; Anthropic’s harness post adds that evaluator loops are worth their cost only when the task is beyond solo reliability; and OpenAI and GitHub both show that high-autonomy coding works best when the repository, tools, and feedback loops are already shaped for the agent. citeturn16view0turn18view0turn19view0turn21view0turn30view1

That leads to a practical rule. If the chatbot improvement is a **bounded hypothesis** — for example, a retrieval tweak, routing rule, citation policy, answer style change, or safety rule — then an intent/spec artifact plus one implementation agent and a reliable evaluation pass is usually the highest-return option. If the problem is a **search problem** — for example, exploring many ranking or prompt variants over hours, running repeated evals, and comparing alternatives — then a multi-agent loop can outperform the bounded approach, but only if you already have a trustworthy eval harness, strict stopping criteria, budget limits, and rollback boundaries. Without those, you have built a token-burning machine, not an engineering system. citeturn18view0turn20view0turn27view0turn32view2

A strong 2026 repo pattern is therefore to separate these concerns explicitly:

```text
/product-intent/
  goals.md
  kpis.md
  constraints.md
  definitions-of-done.md

/specs/
  improve-answer-grounding.md
  reduce-hallucinated-citations.md
  multilingual-retrieval-tuning.md

/evals/
  golden-set.jsonl
  offline-metrics.md
  graders/
  regression-checks/

/agents/
  implementer.agent.md
  evaluator.agent.md
  reviewer.agent.md

/automation/
  scheduled-evals/
  bugfix-runs/
  pr-review/
  hooks/

/docs/decisions/
  adr-*.md
```

This is a synthesis of the 2026 direction, not a vendor-standard template. The important point is the separation: **intent files describe what good looks like; specs/plans describe a concrete change or experiment; agent files describe who does what; automation describes when and how it runs; evals decide whether it was actually good**. That separation is exactly how Anthropic, OpenAI, GitHub, AWS, Microsoft, and Google now structure their own agentic surfaces. citeturn28view1turn30view1turn21view1turn21view2turn22view0turn26view0turn23view2

So the best distilled answer to your question is this:

**You should almost always write intent.**  
**You should often write a plan or spec.**  
**You should sometimes encode an agent flow.**  
**You should only let long-running loops self-optimize when the evaluation and safety harness is stronger than the creative freedom you are granting.** citeturn16view0turn18view0turn36view0turn25view1

## Open questions and limitations

There is still no universally accepted 2026 standard for an “intent file.” The ecosystem is fragmented across `CLAUDE.md`, `AGENTS.md`, `copilot-instructions.md`, path-scoped instructions, prompt files, steering files, skills, hooks, and custom-agent profiles, which is why I would treat “intent-driven development” today as a **helpful design lens**, not yet as a settled industry standard. Several capabilities discussed here are also explicitly still in preview or research preview, including Google agent mode features, Google Managed Agents/Antigravity surfaces, GitHub prompt files, and Claude Code dynamic workflows. citeturn28view1turn30view1turn21view2turn37view1turn23view0turn23view2turn32view0

The Medium article itself is partly paywalled, so the reading above is grounded in the accessible excerpts of the article, adjacent posts by the same author, and comparison against current 2026 vendor documentation and engineering reports. That is enough to evaluate the thesis with high confidence, but it means some of the article’s finer-grained internal terminology may not be fully visible from the public excerpt alone. citeturn1view0turn4view0turn5view0