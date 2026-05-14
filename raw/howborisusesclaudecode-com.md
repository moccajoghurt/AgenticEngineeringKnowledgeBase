

# CHAPTER 1: How Boris Cherny Uses Claude Code
======================================================================

--- [1] (tab 1) ---
1
 Run 5 Claudes in Parallel
 
 
 Boris runs 5 instances of Claude Code simultaneously in his terminal using 5 separate git checkouts of the same repo. He numbers his tabs 1-5 for easy reference and uses system notifications to know when any Claude needs input.

 
 Key detail
 Each tab runs in its own git checkout, so Claude can make changes in parallel without conflicts. Configure iTerm2 notifications to know when any Claude needs attention.
 

 
~/repo-1 $ # Tab 1: Working on feature
~/repo-2 $ # Tab 2: Running tests
~/repo-3 $ # Tab 3: Code review
~/repo-4 $ # Tab 4: Debugging
~/repo-5 $ # Tab 5: Documentation
 

 
 
 View original post
 
 
 
 ← intro
 web+mobile →
 
 

 
 <div class="tab-content"

--- [2] (tab 2) ---
2
 Parallel Web and Mobile Sessions
 
 
 Beyond the terminal, Boris runs 5-10 additional sessions on claude.ai/code. He fluidly hands off between local and web using the & command or --teleport flag.

 He also kicks off sessions from his phone via the Claude iOS app in the morning, then picks them up on his computer later.

 
 Key commands
 & — Background a session

 --teleport — Switch contexts between local and web
 

 
 
 View original post
 
 
 
 ← parallel
 opus →
 
 

 
 <div class="tab-content"

--- [3] (tab 3) ---
3
 Opus 4.5 with Thinking for Everything
 
 
 Boris uses Opus 4.5 with thinking mode for every task. His reasoning:

 
 Why Opus over Sonnet
 "It's the best coding model I've ever used, and even though it's bigger & slower than Sonnet, since you have to steer it less and it's better at tool use, it is almost always faster than using a smaller model in the end."
 

 The takeaway: less steering + better tool use = faster overall results, even with a larger model.

 
 
 View original post
 
 
 
 ← web+mobile
 CLAUDE.md →
 
 

 
 <div class="tab-content"

--- [4] (tab 4) ---
4
 Shared CLAUDE.md Documentation
 
 
 The team shares a single CLAUDE.md file for the Claude Code repo, checked into git. The whole team contributes multiple times a week.

 
 Key practice
 "Anytime we see Claude do something incorrectly we add it to the CLAUDE.md, so Claude knows not to do it next time."
 

 
claude-cli $ cat CLAUDE.md
# Development Workflow

**Always use `bun`, not `npm`.**

# 1. Make changes
# 2. Typecheck (fast)
bun run typecheck

# 3. Run tests
bun run test -- -t "test name" # Single suite
bun run test:file -- "glob" # Specific files

# 4. Lint before committing
bun run lint:file -- "file1.ts" # Specific files
bun run lint # All files

# 5. Before creating PR
bun run lint:claude && bun run test
 

 
 
 View original post
 
 
 
 ← opus
 @.claude →
 
 

 
 <div class="tab-content"

--- [5] (tab 5) ---
5
 @.claude in Code Reviews
 
 
 During code review, Boris tags @.claude on PRs to add learnings to the CLAUDE.md as part of the PR itself.

 They use the Claude Code GitHub Action (/install-github-action) for this. Boris calls it their version of "Compounding Engineering" — inspired by Dan Shipper's concept.

 
// Example PR comment:
nit: use a string literal, not ts enum

@claude add to CLAUDE.md to never use enums,
always prefer literal unions
 

 
 Result
 Claude automatically updates the CLAUDE.md and commits: "Prefer `type` over `interface`; **never use `enum`** (use string literal unions instead)"
 

 
 
 View original post
 
 
 
 ← CLAUDE.md
 plan →
 
 

 
 <div class="tab-content"

--- [6] (tab 6) ---
6
 Start in Plan Mode
 
 
 Most sessions start in Plan mode (shift+tab twice). Boris iterates on the plan with Claude until it's solid, then switches to auto-accept mode.

 
 The workflow
 Plan mode → Refine plan → Auto-accept edits → Claude 1-shots it
 

 
> i want to improve progress notification
 rendering for skills. can you make it look
 and feel a bit more like subagent progress?

▮▮ plan mode on (shift+tab to cycle)
 

 "A good plan is really important to avoid issues down the line."

 
 
 View original post
 
 
 
 ← @.claude
 slash →
 
 

 
 <div class="tab-content"

--- [7] (tab 7) ---
7
 Slash Commands for Inner Loops
 
 
 Boris uses slash commands for workflows he does many times a day. This saves repeated prompting, and Claude can use them too.

 Commands are checked into git under .claude/commands/ and shared with the team.

 
> /commit-push-pr 

 /commit-push-pr Commit, push, and open a PR
 

 
 Power feature
 Slash commands can include inline Bash to pre-compute info (like git status) for quick execution without extra model calls.
 

 
 
 View original post
 
 
 
 ← plan
 subagents →
 
 

 
 <div class="tab-content"

--- [8] (tab 8) ---
8
 Subagents for Common Workflows
 
 
 Boris thinks of subagents as automations for the most common PR workflows:

 
▼ .claude
 ▼ agents
 ↓ build-validator.md
 ↓ code-architect.md
 ↓ code-simplifier.md
 ↓ oncall-guide.md
 ↓ verify-app.md
 

 
 Examples
 code-simplifier — Cleans up code after Claude finishes

 verify-app — Detailed instructions for end-to-end testing
 

 
 
 View original post
 
 
 
 ← slash
 hooks →
 
 

 
 <div class="tab-content"

--- [9] (tab 9) ---
9
 PostToolUse Hooks for Formatting
 
 
 The team uses a PostToolUse hook to auto-format Claude's code. While Claude generates well-formatted code 90% of the time, the hook catches edge cases to prevent CI failures.

 
"PostToolUse": [
 {
 "matcher": "Write|Edit",
 "hooks": [
 {
 "type": "command",
 "command": "bun run format || true"
 }
 ]
 }
]
 

 
 
 View original post
 
 
 
 ← subagents
 perms →
 
 

 
 <div class="tab-content"

--- [10] (tab 10) ---
10
 Pre-Allow Safe Permissions
 
 
 Instead of --dangerously-skip-permissions, Boris uses /permissions to pre-allow common safe commands. Most are shared in .claude/settings.json.

 
> /permissions

Permissions: Allow Ask Deny Workspace

Claude Code won't ask before using allowed tools.

↑ 12. Bash(bq query:*)
 13. Bash(bun run build:*)
 14. Bash(bun run lint:file:*)
 15. Bash(bun run test:*)
 16. Bash(bun run test:file:*)
 17. Bash(bun run typecheck:*)
 18. Bash(bun test:*)
 19. Bash(cc:*)
 20. Bash(comm:*)
> 21. Bash(find:*)
 

 
 
 View original post
 
 
 
 ← hooks
 tools →
 
 

 
 <div class="tab-content"

--- [11] (tab 11) ---
11
 Tool Integrations
 
 
 Claude Code uses all of Boris's tools autonomously:

 
 Searches and posts to Slack (via MCP server)

 Runs BigQuery queries with bq CLI

 Grabs error logs from Sentry

 

 
claude-cli-2 $ cat .mcp.json
{
 "mcpServers": {
 "slack": {
 "type": "http",
 "url": "https://slack.mcp.anthropic.com/mcp"
 }
 }
}
 

 
 
 View original post
 
 
 
 ← perms
 long-run →
 
 

 
 <div class="tab-content"

--- [12] (tab 12) ---
12
 Handle Long-Running Tasks
 
 
 For very long-running tasks, Boris ensures Claude can work uninterrupted:

 
 Options
 (a) Prompt Claude to verify with a background agent when done

 (b) Use an agent Stop hook for deterministic checks

 (c) Use the "ralph-wiggum" plugin (community idea by @GeoffreyHuntley)
 

 For sandboxed environments, he'll use --permission-mode=dontAsk or --dangerously-skip-permissions to avoid blocks.

 
* Reticulating... (1d 2h 47m · ↓ 2.4m tokens · thinking)

> 
 

 
 
 View original post
 
 
 
 ← tools
 verify →
 
 

 
 <div class="tab-content"

--- [13] (tab 13) ---
13
 The Most Important Tip: Verification
 
 
 This is Boris's #1 tip:

 
 Key insight
 "Probably the most important thing to get great results out of Claude Code — give Claude a way to verify its work. If Claude has that feedback loop, it will 2-3x the quality of the final result."
 

 For his own changes to claude.ai/code, Claude uses the Claude Chrome extension to open a browser, test UI changes, and iterate until it works perfectly.

 Verification varies by domain: Bash commands, test suites, simulators, browser testing, etc. The key is giving Claude a way to close the feedback loop.

 
 Takeaway
 Invest in domain-specific verification for optimal performance. Claude tests every single change Boris lands to claude.ai/code.
 

 
 
 View original post
 
 
 
 ← long-run
 back to intro →
 
 
 

 
 
 
 <div class="tab-content active"

--- [0] (tab 0) ---



# CHAPTER 2: More Tips from Boris Cherny
======================================================================

--- [1] (tab 1) ---
1
 Do More in Parallel
 
 
 Spin up 3-5 git worktrees at once, each running its own Claude session in parallel. It's the single biggest productivity unlock, and the top tip from the team.

 
 Why worktrees over checkouts
 Most of the Claude Code team prefers worktrees — it's the reason @amorriscode built native support for them into the Claude Desktop app!
 

 Some people also name their worktrees and set up shell aliases (za, zb, zc) so they can hop between them in one keystroke. Others have a dedicated "analysis" worktree that's only for reading logs and running BigQuery.

 
$ git worktree add .claude/worktrees/my-worktree origin/main

$ cd .claude/worktrees/my-worktree && claude

# Claude Code v2.1.29
# Opus 4.5 · Claude Enterprise
# .claude/worktrees/my-worktree
 

 
 
 View original post
 
 
 
 ← intro
 plan →
 
 

 
 <div class="tab-content"

--- [2] (tab 2) ---
2
 Start Every Complex Task in Plan Mode
 
 
 Pour your energy into the plan so Claude can 1-shot the implementation. Don't keep pushing when things go sideways — switch back to plan mode and re-plan.

 
 Team patterns
 One person has one Claude write the plan, then they spin up a second Claude to review it as a staff engineer. Another says the moment something goes sideways, they switch back to plan mode and re-plan.
 

 They also explicitly tell Claude to enter plan mode for verification steps, not just for the build.

 
> Try "refactor cli.tsx"

▮▮ plan mode on (shift+Tab to cycle)
 

 
 
 View original post
 
 
 
 ← worktrees
 CLAUDE.md →
 
 

 
 <div class="tab-content"

--- [3] (tab 3) ---
3
 Invest in Your CLAUDE.md
 
 
 After every correction, end with: "Update your CLAUDE.md so you don't make that mistake again." Claude is eerily good at writing rules for itself.

 
 Key practice
 Ruthlessly edit your CLAUDE.md over time. Keep iterating until Claude's mistake rate measurably drops.
 

 One engineer tells Claude to maintain a notes directory for every task/project, updated after every PR. They then point CLAUDE.md at it.

 
Memory files · /memory
└ ~/.claude/CLAUDE.md: 76 tokens
└ CLAUDE.md: 4k tokens
 

 
 
 View original post
 
 
 
 ← plan
 skills →
 
 

 
 <div class="tab-content"

--- [4] (tab 4) ---
4
 Create Your Own Skills
 
 
 Create your own skills and commit them to git. Reuse across every project.

 
 Tips from the team
 
 If you do something more than once a day, turn it into a skill or command

 Build a /techdebt slash command and run it at the end of every session to find and kill duplicated code

 Set up a slash command that syncs 7 days of Slack, GDrive, Asana, and GitHub into one context dump

 Build analytics-engineer-style agents that write dbt models, review code, and test changes in dev

 
 

 
 
 View original post
 
 
 
 ← CLAUDE.md
 bugs →
 
 

 
 <div class="tab-content"

--- [5] (tab 5) ---
5
 Claude Fixes Most Bugs by Itself
 
 
 Enable the Slack MCP, then paste a Slack bug thread into Claude and just say "fix." Zero context switching required.

 Or, just say "Go fix the failing CI tests." Don't micromanage how.

 
 Pro tip
 Point Claude at docker logs to troubleshoot distributed systems — it's surprisingly capable at this.
 

 
> fix this https://ant.slack.com/archives/...

● slack - search_public (MCP)(query: "in:C07VBS...")
 Searches for messages in public Slack ch...

'slack_search_public' does NOT generally
for user consent to use 'slack_search_p...
 

 
 
 View original post
 
 
 
 ← skills
 prompting →
 
 

 
 <div class="tab-content"

--- [6] (tab 6) ---
6
 Level Up Your Prompting
 
 
 a. Challenge Claude. Say "Grill me on these changes and don't make a PR until I pass your test." Make Claude be your reviewer. Or, say "Prove to me this works" and have Claude diff behavior between main and your feature branch.

 b. After a mediocre fix, say: "Knowing everything you know now, scrap this and implement the elegant solution."

 c. Write detailed specs and reduce ambiguity before handing work off. The more specific you are, the better the output.

 
 Key insight
 Don't accept the first solution. Push Claude to do better — it usually can.
 

 
 
 View original post
 
 
 
 ← bugs
 terminal →
 
 

 
 <div class="tab-content"

--- [7] (tab 7) ---
7
 Terminal & Environment Setup
 
 
 The team loves Ghostty! Multiple people like its synchronized rendering, 24-bit color, and proper unicode support.

 For easier Claude-juggling, use /statusline to customize your status bar to always show context usage and current git branch. Many of us also color-code and name our terminal tabs, sometimes using tmux — one tab per task/worktree.

 
 Voice dictation
 Use voice dictation. You speak 3x faster than you type, and your prompts get way more detailed as a result. (Hit fn x2 on macOS)
 

 
┌──────────────────────────────────────────┐
│ ● ● ● │ 1 ⌘1 │ 2 ● ⌘2 │ 3 ⌘3 │ 4 │
├──────────────────────────────────────────┤
│ × * Claude Code (node) │
│ │
│ Claude Code v2.1.29 │
│ Opus 4.5 · Claude Enterprise │
│ /code/claude │
└──────────────────────────────────────────┘
 

 
 
 View original post
 
 
 
 ← prompting
 subagents →
 
 

 
 <div class="tab-content"

--- [8] (tab 8) ---
8
 Use Subagents
 
 
 a. Append "use subagents" to any request where you want Claude to throw more compute at the problem.

 b. Offload individual tasks to subagents to keep your main agent's context window clean and focused.

 c. Route permission requests to Opus 4.5 via a hook — let it scan for attacks and auto-approve the safe ones.

 
> use 5 subagents to explore the codebase

● I'll launch 5 explore agents in parallel to...

● Running 5 Explore agents... (ctrl+o to expand)
 ├─ Explore entry points and startup · 10 t...
 │ └ Bash: Find CLI or main entry files
 ├─ Explore React components structure · 14...
 │ └ Bash: ls -la /Users/boris/code/clau...
 ├─ Explore tools implementation · 14 tool...
 │ └ Bash: Find tool implementation files
 ├─ Explore state management · 13 tool uses
 │ └ Search: **/screens/REPL.tsx
 └─ Explore testing infrastructure · 13 to...
 └ Search: test/mocks/**/*.ts
 

 
 
 View original post
 
 
 
 ← terminal
 data →
 
 

 
 <div class="tab-content"

--- [9] (tab 9) ---
9
 Use Claude for Data & Analytics
 
 
 Ask Claude Code to use the "bq" CLI to pull and analyze metrics on the fly. We have a BigQuery skill checked into the codebase, and everyone on the team uses it for analytics queries directly in Claude Code.

 
 Boris's take
 "Personally, I haven't written a line of SQL in 6+ months."
 

 This works for any database that has a CLI, MCP, or API.

 
 
 View original post
 
 
 
 ← subagents
 learning →
 
 

 
 <div class="tab-content"

--- [10] (tab 10) ---
10
 Learning with Claude
 
 
 A few tips from the team to use Claude Code for learning:

 a. Enable the "Explanatory" or "Learning" output style in /config to have Claude explain the why behind its changes.

 b. Have Claude generate a visual HTML presentation explaining unfamiliar code. It makes surprisingly good slides!

 c. Ask Claude to draw ASCII diagrams of new protocols and codebases to help you understand them.

 d. Build a spaced-repetition learning skill: you explain your understanding, Claude asks follow-ups to fill gaps, stores the result.

 
 Key takeaway
 Claude Code isn't just for writing code — it's a powerful learning tool when you configure it to explain and teach.
 

 
 
 View original post
 
 
 
 ← data
 back to intro →
 
 
 

 
 
 
 <div class="tab-content active"

--- [0] (tab 0) ---



# CHAPTER 3: Customize Your Claude
======================================================================

--- [1] (tab 1) ---
1
 Configure Your Terminal
 
 
 A few quick settings to make Claude Code feel right in your terminal:

 
 Key settings
 
 Theme: Run /config to set light/dark mode

 Notifications: Enable notifications for iTerm2, or use a custom notifs hook

 Newlines: If you use Claude Code in an IDE terminal, Apple Terminal, Warp, or Alacritty, run /terminal-setup to enable shift+enter for newlines (so you don't need to type \)

 Vim mode: Run /vim

 
 

 
 
 View original post
 
 
 
 ← intro
 effort →
 
 

 
 <div class="tab-content"

--- [2] (tab 2) ---
2
 Adjust Effort Level
 
 
 Run /model to pick your preferred effort level:

 
 Effort levels
 
 Low — less tokens & faster responses

 Medium — balanced behavior

 High — more tokens & more intelligence

 
 

 Personally, I use High for everything.

 
||| High effort (default) ← → to adjust

Fast mode is ON and available with Opus 4.6
 

 
 
 View original post
 
 
 
 ← terminal
 plugins →
 
 

 
 <div class="tab-content"

--- [3] (tab 3) ---
3
 Install Plugins, MCPs, and Skills
 
 
 Plugins let you install LSPs (now available for every major language), MCPs, skills, agents, and custom hooks.

 Install a plugin from the official Anthropic plugin marketplace, or create your own marketplace for your company. Then, check the settings.json into your codebase to auto-add the marketplaces for your team.

 
 Getting started
 Run /plugin to browse and install plugins.
 

 
 
 View original post
 
 
 
 ← effort
 agents →
 
 

 
 <div class="tab-content"

--- [4] (tab 4) ---
4
 Create Custom Agents
 
 
 To create custom agents, drop .md files in .claude/agents. Each agent can have a custom name, color, tool set, pre-allowed and pre-disallowed tools, permission mode, and model.

 
 Pro tip
 There's a little-known feature that lets you set the default agent used for the main conversation. Just set the "agent" field in your settings.json or use the --agent flag.
 

 
> use the sentry errors agent

sentry-errors(Fetch Sentry error logs)

 Search(pattern: "sentry", path: "src")
 +10 more tool uses (ctrl+o to expand)
 

 Run /agents to get started.

 
 
 View original post
 
 
 
 ← plugins
 permissions →
 
 

 
 <div class="tab-content"

--- [5] (tab 5) ---
5
 Pre-Approve Common Permissions
 
 
 Claude Code uses a sophisticated permission system with a combo of prompt injection detection, static analysis, sandboxing, and human oversight.

 Out of the box, we pre-approve a small set of safe commands. To pre-approve more, run /permissions and add to the allow and block lists. Check these into your team's settings.json.

 
 Wildcard syntax
 We support full wildcard syntax. Try "Bash(bun run *)" or "Edit(/docs/**)"
 

 
> /permissions

Permissions: [Allow] Ask Deny

52. Bash(gh issue view:*)
53. Bash(gh pr checks:*)
54. Bash(gh pr comment:*)
55. Bash(gh pr diff:*)
56. Bash(gh pr list:*)
 

 
 
 View original post
 
 
 
 ← agents
 sandbox →
 
 

 
 <div class="tab-content"

--- [6] (tab 6) ---
6
 Enable Sandboxing
 
 
 Opt into Claude Code's open source sandbox runtime to improve safety while reducing permission prompts.

 Run /sandbox to enable it. Sandboxing runs on your machine, and supports both file and network isolation. Windows support coming soon.

 
 Sandbox modes
 
 Sandbox BashTool, with auto-allow — commands run in sandbox, auto-approved

 Sandbox BashTool, with regular permissions — sandbox + normal permission prompts

 No Sandbox — default behavior

 
 

 
 
 View original post
 
 
 
 ← permissions
 statusline →
 
 

 
 <div class="tab-content"

--- [7] (tab 7) ---
7
 Add a Status Line
 
 
 Custom status lines show up right below the composer, and let you show model, directory, remaining context, cost, and pretty much anything else you want to see while you work.

 Everyone on the Claude Code team has a different statusline. Use /statusline to get started, to have Claude generate a statusline for you based on your .bashrc/.zshrc.

 
> _

[Opus] 📁 my-app | 🌿 feature/auth
█████████░░░░░░░░░ 42% | $0.08 | 🕐 7m 3s
 

 
 
 View original post
 
 
 
 ← sandbox
 keybindings →
 
 

 
 <div class="tab-content"

--- [8] (tab 8) ---
8
 Customize Your Keybindings
 
 
 Did you know every key binding in Claude Code is customizable?

 Run /keybindings to re-map any key. Settings live reload so you can see how it feels immediately.

 
 How it works
 Keybindings are stored in ~/.claude/keybindings.json. Claude can generate the config for you — just describe what you want.
 

 
 
 View original post
 
 
 
 ← statusline
 hooks →
 
 

 
 <div class="tab-content"

--- [9] (tab 9) ---
9
 Set Up Hooks
 
 
 Hooks are a way to deterministically hook into Claude's lifecycle. Use them to:

 
 Use cases
 
 Automatically route permission requests to Slack or Opus

 Nudge Claude to keep going when it reaches the end of a turn (you can even kick off an agent or use a prompt to decide whether Claude should keep going)

 Pre-process or post-process tool calls, e.g. to add your own logging

 
 

 Ask Claude to add a hook to get started.

 
 
 View original post
 
 
 
 ← keybindings
 spinners →
 
 

 
 <div class="tab-content"

--- [10] (tab 10) ---
10
 Customize Your Spinner Verbs
 
 
 It's the little things that make CC feel personal. Ask Claude to customize your spinner verbs to add or replace the default list with your own verbs.

 Check the settings.json into source control to share verbs with your team.

 
> in my settings, make my spinner verbs star trek themed.

● Update(~/.claude/settings.json)

✱ Beaming up… (esc to interrupt)
 

 
 
 View original post
 
 
 
 ← hooks
 output →
 
 

 
 <div class="tab-content"

--- [11] (tab 11) ---
11
 Use Output Styles
 
 
 Run /config and set an output style to have Claude respond using a different tone or format.

 
 Recommended styles
 
 Explanatory — great when getting familiar with a new codebase, to have Claude explain frameworks and code patterns as it works

 Learning — have Claude coach you through making code changes

 Custom — create your own output styles to adjust Claude's voice the way you like

 
 

 
 
 View original post
 
 
 
 ← spinners
 customize →
 
 

 
 <div class="tab-content"

--- [12] (tab 12) ---
12
 Customize All the Things!
 
 
 Claude Code is built to work great out of the box. When you do customize, check your settings.json into git so your team can benefit, too.

 We support configuring for your codebase, for a sub-folder, for just yourself, or via enterprise-wide policies.

 
 By the numbers
 Pick a behavior, and it is likely that you can configure it. We support 37 settings and 84 env vars (use the "env" field in your settings.json to avoid wrapper scripts).
 

 
 
 View original post
 
 
 
 ← output
 back to intro →
 
 
 

 
 
 
 <div class="tab-content active"

--- [0] (tab 0) ---



# CHAPTER 4: Built-in Worktree Support
======================================================================

--- [1] (tab 1) ---
1
 Use claude --worktree for Isolation
 
 
 To run Claude Code in its own git worktree, just start it with the --worktree option. You can name your worktree, or have Claude name it for you.

 Use this to run multiple parallel Claude Code sessions in the same git repo, without the code edits clobbering each other.

 
$ claude --worktree my_worktree

# You can also pass --tmux to launch in its own Tmux session
$ claude --worktree my_worktree --tmux
 

 
 What changed
 The Claude Code Desktop app has had built-in support for worktrees for a while — now it's in the CLI too.
 

 
 
 View original post
 
 
 
 ← intro
 desktop →
 
 

 
 <div class="tab-content"

--- [2] (tab 2) ---
2
 Use Worktree Mode in the Desktop App
 
 
 If you prefer not to use the terminal, head to the Code tab in the Claude Desktop app and check the worktree checkbox.

 
 How to enable
 Open the Claude Desktop app → Code tab → check the "worktree" checkbox. That's it.
 

 
 
 View original post
 
 
 
 ← cli
 subagents →
 
 

 
 <div class="tab-content"

--- [3] (tab 3) ---
3
 Subagents Now Support Worktrees
 
 
 Subagents can also use worktree isolation to do more work in parallel. This is especially powerful for large batched changes and code migrations.

 To use it, ask Claude to use worktrees for its agents. Available in CLI, Desktop app, IDE extensions, web, and Claude Code mobile app.

 
> Migrate all sync io to async. Batch up the changes,
 and launch 10 parallel agents with worktree isolation.
 Make sure each agent tests its changes end to end,
 then have it put up a PR.
 

 
 
 View original post
 
 
 
 ← desktop
 agents →
 
 

 
 <div class="tab-content"

--- [4] (tab 4) ---
4
 Custom Agents Support Git Worktrees
 
 
 You can also make subagents always run in their own worktree. To do that, just add isolation: worktree to your agent frontmatter.

 
# .claude/agents/worktree-worker.md
---
name: worktree-worker
model: haiku
isolation: worktree
---
 

 
 
 View original post
 
 
 
 ← subagents
 non-git →
 
 

 
 <div class="tab-content"

--- [5] (tab 5) ---
5
 Also Available for Non-Git Source Control
 
 
 If you're a Mercurial, Perforce, or SVN user, define worktree hooks to benefit from isolation without having to use Git.

 
$ cat .claude/settings.json
{
 ...
 "hooks": {
 "WorktreeCreate": [
 { "command": "jj workspace add \"$(cat /dev/stdin | jq -r '.name')\"" }
 ],
 "WorktreeRemove": [
 { "command": "jj workspace forget \"$(cat /dev/stdin | jq -r '.worktree_path')\"" }
 ]
 },
 ...
}
 

 
 
 View original post
 
 
 
 ← agents
 back to intro →
 
 
 

 
 
 
 <div class="tab-content active"

--- [0] (tab 0) ---



# CHAPTER 5: Ship to Production
======================================================================

--- [1] (tab 1) ---
1
 /simplify — Improve Code Quality
 
 
 Use parallel agents to improve code quality, tune code efficiency, and ensure CLAUDE.md compliance. Just append /simplify to any prompt.

 
> hey claude make this code change then run /simplify
 

 
 What it does
 Runs parallel agents that review your changed code for reuse opportunities, quality issues, and efficiency improvements — all in one pass.
 

 
 
 View original post
 
 
 
 ← intro
 /batch →
 
 

 
 <div class="tab-content"

--- [2] (tab 2) ---
2
 /batch — Parallel Code Migrations
 
 
 Interactively plan out code migrations, then execute in parallel using dozens of agents. Each agent runs with full isolation using git worktrees, testing its work before putting up a PR.

 
> /batch migrate src/ from Solid to React
 

 
 How it works
 You plan the migration interactively, then /batch fans out the work to parallel agents — each in its own worktree, each testing and creating a PR independently.
 

 
 
 View original post
 
 
 
 ← /simplify
 back to intro →
 
 
 

 
 
 
 <div class="tab-content active"

--- [0] (tab 0) ---



# CHAPTER 6: Three Features. Four Days.
======================================================================

--- [1] (tab 1) ---
1
 /loop — Schedule Recurring Tasks
 
 
 Use /loop to schedule recurring tasks for up to 3 days at a time. Claude runs your prompt on an interval, handling long-running workflows autonomously.

 
> /loop babysit all my PRs. Auto-fix build issues and when comments come in, use a worktree agent to fix them
 

 
> /loop every morning use the Slack MCP to give me a summary of top posts I was tagged in
 

 
 What it does
 Schedules a prompt to run on a recurring interval. Use it for PR babysitting, Slack summaries, deploy monitoring, or any repeating workflow — running for up to 3 days unattended.
 

 
 
 Learn more: Run prompts on a schedule
 
 
 
 ← intro
 code-review →
 
 

 
 <div class="tab-content"

--- [2] (tab 2) ---
2
 Code Review — Agents Hunt for Bugs
 
 
 When a PR opens, Claude dispatches a team of agents to hunt for bugs. Anthropic built it for themselves first — code output per engineer is up 200% this year, and reviews were the bottleneck.

 Boris personally used it for weeks before launch. It catches real bugs he wouldn't have noticed otherwise.

 
# A PR opens on your repo
# Claude Code automatically:
# 1. Reads the diff
# 2. Dispatches specialized review agents
# 3. Posts inline comments on real bugs
 

 
 What it does
 Automatically reviews every PR with a team of agents. Each agent focuses on a different concern — logic errors, security issues, performance regressions — then posts inline comments directly on the PR.
 

 
 
 View original post
 
 
 
 ← /loop
 /btw →
 
 

 
 <div class="tab-content"

--- [3] (tab 3) ---
3
 /btw — Ask Questions While Claude Works
 
 
 A slash command for side-chain conversations while Claude is actively working. Single-turn, no tool calls, but has full context of the conversation. Built by @ErikSchluntz as a side project — 1.5M views on the launch tweet.

 
# Claude is mid-task, refactoring auth middleware...
> /btw what does the retry logic do?
 

 
# Claude responds inline without stopping its work:
The retry logic in auth.ts uses exponential backoff
with a max of 3 attempts. It catches 401/403 errors
and refreshes the token before retrying.
 

 
 What it does
 Lets you ask a quick question mid-task without interrupting Claude's flow. The response is single-turn with no tool calls, but Claude has full context of what it's working on — so answers are grounded in the current conversation.
 

 
 
 View original post
 
 
 
 ← code-review
 back to intro →
 
 
 

 
 
 
 <div class="tab-content active"

--- [0] (tab 0) ---



# CHAPTER 7: End of Week Ships
======================================================================

--- [1] (tab 1) ---
1
 /effort — Max Reasoning Mode
 
 
 Set effort to 'max' and Claude reasons for longer, using as many tokens as needed. Burns through your usage limits faster, so you activate it per session.

 
> /effort max
 

 
# Four levels available:
# low - quick answers, minimal reasoning
# medium - balanced (default)
# high - deeper reasoning
# max - reasons as long as needed
 

 
 What it does
 Sets the reasoning effort level for the current session. At 'max', Claude thinks longer and uses more tokens per response — useful for hard debugging, architecture decisions, or tricky code where you want Claude to really think it through.
 

 
 
 View original post
 
 
 
 ← intro
 remote →
 
 

 
 <div class="tab-content"

--- [2] (tab 2) ---
2
 Remote Control — Spawn New Sessions
 
 
 Run claude remote-control and then spawn a new local session directly from the mobile app. Available on Max, Team, and Enterprise (v2.1.74+).

 
$ claude remote-control

# Then open the Claude mobile app
# Tap "Code" → start a new session
# Claude connects to your local machine
 

 
 What it does
 Lets you start fresh Claude Code sessions from your phone while connected to your local dev environment. Walk away from your desk, think of something, and kick off a task from mobile — Claude runs on your machine.
 

 
 
 View original post
 
 
 
 ← /effort
 voice →
 
 

 
 <div class="tab-content"

--- [3] (tab 3) ---
3
 Voice Mode — Talk to Claude Code
 
 
 Voice mode is now rolled out to 100% of users, including in Claude Code Desktop and Cowork. Sometimes you need somebody to talk to.

 
# In Claude Code Desktop or Cowork:
# Click the microphone icon
# Talk naturally — Claude hears you and responds

🎙 "Hey Claude, fix all the bugs in this repo."
 

 
 What it does
 Lets you speak to Claude Code instead of typing. Available in Desktop and Cowork — useful for hands-free coding, dictating complex requirements, or when you think faster than you type.
 

 
 
 View original post
 
 
 
 ← remote
 setup →
 
 

 
 <div class="tab-content"

--- [4] (tab 4) ---
4
 Setup Scripts — Automate Cloud Environments
 
 
 Add a setup script in Claude Code on the web and desktop. It runs before Claude Code launches on a cloud environment — install dependencies, configure settings, set env vars.

 
# In "Update cloud environment" settings:

# Name:
apps

# Setup script (runs on new session start):
#!/bin/bash
yarn install
 

 
 What it does
 Runs a bash script automatically when a new Claude Code session starts on a cloud environment. Skipped when resuming an existing session. Use it to install dependencies, set up configs, or prepare the environment before Claude starts working.
 

 
 
 View original post
 
 
 
 ← voice
 --name →
 
 

 
 <div class="tab-content"

--- [5] (tab 5) ---
5
 claude --name — Name Your Sessions
 
 
 Name your session at launch with the --name flag. Makes it easy to identify sessions when running multiple in parallel.

 
$ claude --name "auth-refactor"

# Now your session shows up as "auth-refactor"
# instead of a generic session ID
 

 
 What it does
 Gives your Claude Code session a human-readable name on start. Especially useful when juggling multiple worktrees or sessions — you can tell at a glance which session is doing what.
 

 
 
 View original post
 
 
 
 ← setup
 auto-name →
 
 

 
 <div class="tab-content"

--- [6] (tab 6) ---
6
 Auto Session Naming After Plan Mode
 
 
 After plan mode, Claude will automatically name your session based on what you're working on. No manual naming needed.

 
# Enter plan mode, describe your task:
> shift+tab
[plan]> Refactor the auth middleware to use JWT

# After exiting plan mode, session is auto-named:
# Session: "refactor-auth-jwt"
 

 
 What it does
 Claude infers a descriptive session name from your plan mode conversation. Pairs well with claude --name — use --name when you know what you're doing upfront, and let auto-naming handle it when you start by planning.
 

 
 
 View original post
 
 
 
 ← --name
 /color →
 
 

 
 <div class="tab-content"

--- [7] (tab 7) ---
7
 /color — Customize Prompt Color
 
 
 Change the color of the prompt input with /color. Useful for visually distinguishing sessions when running multiple in parallel.

 
> /color

# Pick a color for this session's prompt
# Helps tell sessions apart at a glance
 

 
 What it does
 Sets the color of your prompt input for the current session. When you have 3-5 sessions open in different terminals, color-coding them makes it instantly clear which is which.
 

 
 
 View original post
 
 
 
 ← auto-name
 postcompact →
 
 

 
 <div class="tab-content"

--- [8] (tab 8) ---
8
 PostCompact Hook — React to Context Compression
 
 
 A new hook event: PostCompact. Fires after Claude compresses its conversation context, letting you inject instructions or run commands when compaction happens.

 
# In your hooks config:
"hooks": {
 "PostCompact": [{
 "matcher": "",
 "hooks": [{
 "type": "command",
 "command": "echo 'Context was compacted'"
 }]
 }]
}
 

 
 What it does
 Fires after Claude compresses its context window. Use it to re-inject critical instructions that might get lost during compaction, log when compaction happens, or trigger any automation you need when the context resets.
 

 
 
 View original post
 
 
 
 ← /color
 back to intro →
 
 
 

 
 
 
 <div class="tab-content active"

--- [0] (tab 0) ---



# CHAPTER 8: New Superpowers
======================================================================

--- [1] (tab 1) ---
1
 Auto Mode — A Safer Way to Skip Permissions
 
 
 Instead of approving every file write and bash command, or skipping permissions entirely with --dangerously-skip-permissions, auto mode lets Claude make permission decisions on your behalf.

 
# Enable auto mode
$ claude --enable-auto-mode

# Or cycle with shift+tab during a session:
# plan mode → auto mode → normal mode
 

 
 How it works
 Anthropic built and tested classifiers that evaluate each action before it runs. Safe operations (reading files, running tests) get auto-approved. Risky ones (deleting files, force-pushing, running unknown scripts) still get flagged. It's the middle ground between clicking "approve" 50 times per session and yolo-ing with no safety net.
 

 Boris's take: "no 👏 more 👏 permission prompts 👏"

 
 
 View original post
 
 
 
 ← intro
 /schedule →
 
 

 
 <div class="tab-content"

--- [2] (tab 2) ---
2
 /schedule — Cloud Jobs from Your Terminal
 
 
 Use /schedule to create recurring cloud-based jobs for Claude, directly from the terminal. Unlike /loop (which runs locally for up to 3 days), scheduled jobs run in the cloud — they work even when your laptop is closed.

 
# Schedule a daily docs update
$ /schedule a daily job that looks at all PRs shipped
 since yesterday and update our docs based on the
 changes. Use the Slack MCP to message #docs-update
 with the changes
 

 
 Use cases
 The Anthropic team uses these internally to automatically resolve CI failures, push doc updates, and power automations that need to exist beyond a closed laptop. Think of it as cron jobs, but Claude does the work.
 

 
 
 View original post
 
 
 
 ← auto mode
 iMessage →
 
 

 
 <div class="tab-content"

--- [3] (tab 3) ---
3
 iMessage Plugin — Text Claude from Your Phone
 
 
 iMessage is now available as a Claude Code channel. Install the plugin and text Claude like you'd text a friend — from any Apple device.

 
# Install the iMessage plugin
$ /plugin install imessage@claude-plugins-official
 

 
 What it does
 Claude Code becomes a contact in your Messages app. Send it tasks, get responses as iMessages. Works from your iPhone, iPad, or Mac — no terminal needed. Pairs well with remote control sessions for kicking off work from anywhere.
 

 
 
 View original post
 
 
 
 ← /schedule
 memory →
 
 

 
 <div class="tab-content"

--- [4] (tab 4) ---
4
 Auto-Memory & Auto-Dream — Persistent, Self-Cleaning Memory
 
 
 Claude Code now has a built-in memory system. Run /memory to configure it.

 
# View and configure memory settings
$ /memory

# Memory types:
# User memory → saved in ~/.claude/CLAUDE.md
# Project memory → saved in ./CLAUDE.md

# Trigger a dream (memory consolidation)
$ /dream
 

 
 Auto-memory
 When enabled, Claude automatically saves preferences, corrections, and patterns between sessions. No manual CLAUDE.md editing needed — Claude writes the memories for you.
 

 
 Auto-dream
 As memory accumulates, it can get messy — outdated assumptions, overlapping notes, low-signal entries. Auto-dream runs a subagent that periodically reviews past sessions, keeps what matters, removes what doesn't, and merges insights into cleaner structured memory. The naming maps to how REM sleep consolidates short-term memory into long-term storage.
 
 
 
 ← iMessage
 back to intro →
 
 
 

 
 
 
 <div class="tab-content active"

--- [0] (tab 0) ---



# CHAPTER 9: Hidden & Underutilized Features
======================================================================

--- [1] (tab 1) ---
1
 Claude Code Has a Mobile App
 
 
 Did you know Claude Code has a mobile app? Boris writes a lot of his code from the iOS app. It's a convenient way to make changes without opening a laptop.

 
 How to use it
 Download the Claude app for iOS/Android, then tap the Code tab on the left. You get a full Claude Code session right from your phone.
 

 
 
 View original post
 
 
 
 ← intro
 teleport →
 
 

 
 <div class="tab-content"

--- [2] (tab 2) ---
2
 Move Sessions Between Devices
 
 
 Move sessions back and forth between mobile/web/desktop and terminal.

 
# Continue a cloud session on your machine
$ claude --teleport
# or
$ /teleport

# Control a local session from phone/web
$ /remote-control
 

 
 Boris's setup
 "I have 'Enable Remote Control for all sessions' set in my /config."
 

 
 
 View original post
 
 
 
 ← mobile
 loops →
 
 

 
 <div class="tab-content"

--- [3] (tab 3) ---
3
 /loop and /schedule — Automated Workflows
 
 
 Two of the most powerful features in Claude Code. Use these to schedule Claude to run automatically at a set interval, for up to a week at a time.

 
# Boris's running loops:
$ /loop 5m /babysit
# auto-address code review, auto-rebase, shepherd PRs

$ /loop 30m /slack-feedback
# auto put up PRs for Slack feedback every 30 mins

$ /loop /post-merge-sweeper
# put up PRs to address missed code review comments

$ /loop 1h /pr-pruner
# close out stale and unnecessary PRs
 

 
 Pro tip
 Experiment with turning workflows into skills + loops. It's powerful.
 

 
 
 View original post
 
 
 
 ← teleport
 hooks →
 
 

 
 <div class="tab-content"

--- [4] (tab 4) ---
4
 Hooks — Deterministic Agent Lifecycle Logic
 
 
 Use hooks to deterministically run logic as part of the agent lifecycle.

 
 Examples
 
 Dynamically load in context each time you start Claude (SessionStart)

 Log every bash command the model runs (PreToolUse)

 Route permission prompts to WhatsApp for you to approve/deny (PermissionRequest)

 Poke Claude to keep going whenever it stops (Stop)

 
 

 See code.claude.com/docs/en/hooks

 
 
 View original post
 
 
 
 ← loops
 dispatch →
 
 

 
 <div class="tab-content"

--- [5] (tab 5) ---
5
 Cowork Dispatch
 
 
 Boris uses Dispatch every day to catch up on Slack and emails, manage files, and do things on his laptop when he's not at a computer.

 "When I'm not coding, I'm dispatching."

 
 What it is
 Dispatch is a secure remote control for the Claude Desktop app. It can use your MCPs, browser, and computer, with your permission.
 

 
 
 View original post
 
 
 
 ← hooks
 chrome →
 
 

 
 <div class="tab-content"

--- [6] (tab 6) ---
6
 Use the Chrome Extension for Frontend Work
 
 
 The most important tip for using Claude Code is: give Claude a way to verify its output. Once you do that, Claude will iterate until the result is great.

 Think of it like any other engineer: if you ask someone to build a website but they aren't allowed to use a browser, will the result look good? Probably not. But if you give them a browser, they will write code and iterate until it looks good.

 
 Boris's workflow
 "I use the Chrome extension every time I work on web code. It tends to work more reliably than other similar MCPs."
 

 Download the extension for Chrome/Edge.

 
 
 View original post
 
 
 
 ← dispatch
 desktop →
 
 

 
 <div class="tab-content"

--- [7] (tab 7) ---
7
 Desktop App — Auto Start and Test Web Servers
 
 
 Use the Claude Desktop app to have Claude automatically start and test web servers.

 
 What it does
 The Desktop app bundles in the ability for Claude to automatically run your web server and even test it in a built-in browser. You can set up something similar in CLI or VSCode using the Chrome extension, or just use the Desktop app.
 

 
 
 View original post
 
 
 
 ← chrome
 fork →
 
 

 
 <div class="tab-content"

--- [8] (tab 8) ---
8
 Fork Your Session
 
 
 People often ask how to fork an existing session. Two ways:

 
# Option 1: From inside your session
$ /branch

# Option 2: From the CLI
$ claude --resume <session-id> --fork-session
 

 
 What happens
 Claude creates a branched conversation. You're now in the branch. To resume the original, use the session ID it gives you.
 

 
 
 View original post
 
 
 
 ← desktop
 /btw →
 
 

 
 <div class="tab-content"

--- [9] (tab 9) ---
9
 /btw — Side Queries While Claude Works
 
 
 Boris uses this all the time to answer quick questions while the agent works.

 
> /btw how do i spell daushund?

 dachshund — German for "badger dog"
 (dachs = badger, hund = dog).
 

 
 How it works
 Single-turn, no tool calls, but has full context of the conversation. Claude responds inline without stopping its work.
 

 
 
 View original post
 
 
 
 ← fork
 worktrees →
 
 

 
 <div class="tab-content"

--- [10] (tab 10) ---
10
 Use Git Worktrees
 
 
 Claude Code ships with deep support for git worktrees. Worktrees are essential for doing lots of parallel work in the same repository. Boris has dozens of Claudes running at all times.

 
# Start a new session in a worktree
$ claude -w

# Or check the "worktree" checkbox in Desktop app
 

 
 Non-git VCS
 For non-git VCS users, use the WorktreeCreate hook to add your own logic for worktree creation.
 

 
 
 View original post
 
 
 
 ← /btw
 /batch →
 
 

 
 <div class="tab-content"

--- [11] (tab 11) ---
11
 /batch — Fan Out Massive Changesets
 
 
 /batch interviews you, then has Claude fan out the work to as many worktree agents as it takes (dozens, hundreds, even thousands) to get it done.

 
 Use cases
 Use it for large code migrations and other kinds of parallelizable work. Each agent runs in its own worktree with full isolation.
 

 
 
 View original post
 
 
 
 ← worktrees
 --bare →
 
 

 
 <div class="tab-content"

--- [12] (tab 12) ---
12
 --bare — Speed Up SDK Startup by 10x
 
 
 By default, when you run claude -p (or the TypeScript or Python SDKs) it searches for local CLAUDE.md's, settings, and MCPs. But for non-interactive usage, most of the time you want to explicitly specify what to load.

 
$ claude -p "summarize this codebase" \
 --output-format=stream-json \
 --verbose \
 --bare
 

 
 Why it matters
 This was a design oversight when the SDK was first built. In a future version, the default will flip to --bare. For now, opt in with the flag to get up to 10x faster startup.
 

 
 
 View original post
 
 
 
 ← /batch
 --add-dir →
 
 

 
 <div class="tab-content"

--- [13] (tab 13) ---
13
 --add-dir — Give Claude Access to More Folders
 
 
 When working across multiple repositories, Boris usually starts Claude in one repo and uses --add-dir (or /add-dir) to let Claude see the other repo. This tells Claude about the repo and gives it permissions to work in it.

 
# At launch
$ claude --add-dir /path/to/other-repo

# During a session
> /add-dir /path/to/other-repo
 

 
 Team setup
 Add "additionalDirectories" to your team's settings.json to always load in additional folders when starting Claude Code.
 

 
 
 View original post
 
 
 
 ← --bare
 --agent →
 
 

 
 <div class="tab-content"

--- [14] (tab 14) ---
14
 --agent — Custom System Prompt & Tools
 
 
 Custom agents are a powerful primitive that often gets overlooked.

 
# Define an agent
$ cat .claude/agents/ReadOnly.md
---
name: ReadOnly
description: Read-only agent restricted to the Read tool only
color: blue
tools: Read
---

You are a read-only agent that cannot edit files or run bash.

# Launch it
$ claude --agent=ReadOnly
 

 
 How it works
 Define a new agent in .claude/agents, then run claude --agent=<your agent's name>. Each agent can have a custom name, color, tool set, and system prompt.
 

 
 
 View original post
 
 
 
 ← --add-dir
 /voice →
 
 

 
 <div class="tab-content"

--- [15] (tab 15) ---
15
 /voice — Voice Input
 
 
 Fun fact: Boris does most of his coding by speaking to Claude, rather than typing.

 
 How to use it
 
 CLI: Run /voice then hold the space bar

 Desktop: Press the voice button

 iOS: Enable dictation in your iOS settings

 
 

 
 
 View original post
 
 
 
 ← --agent
 back to intro →
 
 
 

 
 
 
 <div class="tab-content active"

--- [0] (tab 0) ---



# CHAPTER 10: New Feature Launches
======================================================================

--- [1] (tab 1) ---
1
 Routines — Scheduled & Event-Driven Claude Code
 
 
 Claude announced Routines in Claude Code — research preview, Apr 14 2026. Configure a routine once (prompt, repo, connectors), and it runs on a schedule, from an API call, or in response to a GitHub event. Runs on Anthropic infra — no laptop needed.

 
 Triggers
 
 Schedule — cron expression

 GitHub event — PR opened/merged, release published, issue opened

 API — POST to a webhook URL with token

 
 

 
 Connectors
 GitHub, Linear — extend with your own. Each routine has its own API endpoint, so you can point alerts, deploy hooks, or internal tools at Claude directly.
 

 Example use case: POST an alert payload to the routine's webhook. Claude finds the owning service and posts a triage summary to #oncall.

 
 
 View original post
 
 
 
 ← intro
 /rewind →
 
 

 
 <div class="tab-content"

--- [2] (tab 2) ---
2
 Rewind Over Correcting
 
 
 From Thariq (Apr 15, 2026): the single habit that signals good context management is rewind, not correction.

 When Claude goes down a wrong path, don't type "that didn't work, try X instead." That keeps the failed attempt in your context and pollutes the window. Instead, rewind and re-prompt with what you learned.

 
# jump back to a previous message, drop everything after it
$ /rewind
# or in the terminal: double-tap Esc
 

 
 The math
 Correcting: context = file reads + failed attempt + correction + fix.

 Rewinding: context = file reads + one informed prompt + fix.
 

 You can also use "summarize from here" to have Claude summarize its learnings into a handoff message before rewinding — a message from the next iteration of Claude to its past self.

 
 
 View original post
 
 
 
 ← routines
 /compact vs /clear →
 
 

 
 <div class="tab-content"

--- [3] (tab 3) ---
3
 /compact vs /clear — Know the Difference
 
 
 Two ways to shed weight from a long session. They feel similar but behave very differently.

 
 /compact — lossy LLM summary
 Claude summarizes the conversation and replaces the history with that summary. Cheap, keeps momentum, details can be fuzzy. You're trusting Claude to decide what mattered.
 

 
# steer the compaction with a hint
$ /compact focus on the auth refactor, drop the test debugging
 

 
 /clear — hand-written brief
 You write down what matters ("we're refactoring the auth middleware, constraint is X, files are A and B, we've ruled out approach Y") and start clean. More work, but the context is exactly what you decided.
 

 Rule of thumb: starting a genuinely new task → new session with /clear. Related task where you still need some context → /compact with a hint.

 
 
 View original post
 
 
 
 ← /rewind
 auto-compact →
 
 

 
 <div class="tab-content"

--- [4] (tab 4) ---
4
 Lower Your Auto-Compact Threshold
 
 
 Context rot — model performance degrading as context grows — kicks in around 300-400k tokens on the 1M context model. You can set your autocompact threshold to force earlier compaction and effectively lower your context window.

 
# 400k is Thariq's recommended compromise
$ CLAUDE_CODE_AUTO_COMPACT_WINDOW=400000 claude
 

 
 Why this works
 Stays below the rot zone while still getting most of the 1M benefit. Context windows are a hard cutoff — when you near the end, you're forced to compact. Forcing it earlier means your compaction happens while the model is still sharp.
 

 Pair with proactive /compact <hint> when you feel bad-compact risk (autocompact fires mid-task and summarizes the wrong things).

 Docs: Claude Code settings

 
 
 View original post
 
 
 
 ← /compact vs /clear
 delegate →
 
 

 
 <div class="tab-content"

--- [5] (tab 5) ---
5
 Delegation over Guidance
 
 
 From Cat Wu (Apr 16, 2026) on Opus 4.7 in Claude Code: "The model performs best if you treat it like an engineer you're delegating to, not a pair programmer you're guiding line by line."

 This is a mental model shift. The old workflow: describe a step, watch the output, correct, describe the next step. High interrupt frequency, you're always in the loop.

 
 The new workflow
 Write a crisp brief. Launch Claude. Come back when it's done — or when it asks a real question. Fewer interruptions, more autonomous runs, higher quality output.
 

 When Claude asks too many clarifying questions or goes off-track, that's usually a signal that your brief was incomplete — not that the model needs more hand-holding. Invest in the upfront brief (see next tip) and let Opus 4.7 do its thing.

 
 
 View original post
 
 
 
 ← auto-compact
 full context →
 
 

 
 <div class="tab-content"

--- [6] (tab 6) ---
6
 Full Task Context Upfront
 
 
 The delegation model from Tip 5 only works if Claude has what it needs. Cat's second tip: "Give Claude Code your full task context upfront: goal, constraints, acceptance criteria in the first turn."

 
 The three things to include
 
 Goal — what success looks like in plain language

 Constraints — non-goals, things not to touch, perf/API contracts

 Acceptance criteria — how you'll verify the work is done right

 
 

 
# Good: full context upfront
Goal: add rate limiting to the /api/login endpoint

Constraints:
- don't modify the DB schema
- keep the existing auth flow unchanged
- use Redis (already configured)

Acceptance criteria:
- 5 req/min per IP, returns 429 on limit
- existing tests still pass
- new test case for the rate-limit behavior
 

 If Claude starts with all three, it plans around the full problem space. If it starts with just "add rate limiting," it'll make assumptions you'll have to correct later — and every correction costs context.

 
 
 View original post
 
 
 
 ← delegate
 xhigh →
 
 

 
 <div class="tab-content"

--- [7] (tab 7) ---
7
 xhigh — New Default Effort for Opus 4.7
 
 
 Opus 4.7 in Claude Code defaults to xhigh — a new effort level beyond the low/medium/high/max scale Tip 34 described. The model reasons longer before acting, which pairs with the delegation shift: think harder once, rather than iterate fast and bounce back to you.

 
# check or change the effort level
$ /effort
 

 
 Why xhigh is the new default
 xhigh effort + a full-context brief = one-shot completion of bigger tasks than previous Opus models could handle. The default change signals that Opus 4.7 is expected to run more autonomously, which benefits from more reasoning tokens upfront.
 

 Drop it down if you want speed over depth, or leave it alone for most work. Available through /effort just like the other levels.

 
 
 View original post
 
 
 
 ← full context
 back to intro →
 
 
 

 
 
 
 <div class="tab-content active"

--- [0] (tab 0) ---



# CHAPTER 11: Mastering Opus 4.7
======================================================================

--- [1] (tab 1) ---
1
 Auto Mode + Parallel Claudes
 
 
 Opus 4.7 loves complex, long-running tasks — deep research, refactoring code, building complex features, iterating until it hits a performance benchmark. In the past, you either had to babysit the model or use --dangerously-skip-permissions.

 
 Auto mode changes the game
 Permission prompts are routed to a model-based classifier. If it's safe, it's auto-approved. No more babysitting while the model runs. More than that — it means you can run more Claudes in parallel. Once a Claude is cooking, switch focus to the next one.
 

 Shift-tab to enter auto mode in the CLI, or choose it in the dropdown in Desktop or VSCode. Available for Max, Teams, and Enterprise.

 
 
 View original post
 
 
 
 ← intro
 /fewer-perms →
 
 

 
 <div class="tab-content"

--- [2] (tab 2) ---
2
 /fewer-permission-prompts — Tune Your Allowlist
 
 
 A new skill that scans through your session history to find common bash and MCP commands that are safe but caused repeated permission prompts.

 
# scan your history and get recommendations
$ /fewer-permission-prompts
 

 
 What it does
 Recommends a list of commands to add to your permissions allowlist. Use it to tune up your permissions and avoid unnecessary prompts — especially useful if you don't use auto mode.
 

 
 
 View original post
 
 
 
 ← auto mode
 recaps →
 
 

 
 <div class="tab-content"

--- [3] (tab 3) ---
3
 Recaps — Know What Happened While You Were Away
 
 
 Shipped alongside Opus 4.7. Recaps are short summaries of what an agent did and what's next. Useful when returning to a long-running session after a few minutes or a few hours.

 
✻ Cogitated for 6m 27s

✻ recap: Fixing the post-submit transcript
 shift bug. The styling-flash part is shipped
 as PR #29869 (auto-merge on, posted to stamps).
 Next: I need a screen recording of the remaining
 horizontal rewrap on `cc -c` to target that
 separate cause. (disable recaps in /config)
 

 Pairs naturally with auto mode — you launch Claude, switch focus, come back, and immediately see what happened and what's next without scrolling through tool output. Disable in /config if you prefer the old behavior.

 
 
 View original post
 
 
 
 ← /fewer-perms
 /focus →
 
 

 
 <div class="tab-content"

--- [4] (tab 4) ---
4
 Focus Mode — See Only the Final Result
 
 
 Boris: "I've been loving the new focus mode in the CLI, which hides all the intermediate work to just focus on the final result. The model has reached a point where I generally trust it to run the right commands and make the right edits. I just look at the final result."

 
# toggle focus mode on/off
$ /focus
 

 
 When to use it
 When you trust the model enough that watching every file read and bash command is noise. Focus mode shows you what changed, not how it got there. A natural complement to auto mode — one removes permission prompts, the other removes visual clutter.
 

 
 
 View original post
 
 
 
 ← recaps
 effort →
 
 

 
 <div class="tab-content"

--- [5] (tab 5) ---
5
 Effort Mastery — xhigh, max, and Adaptive Thinking
 
 
 Opus 4.7 uses adaptive thinking instead of fixed thinking budgets. The model decides when thinking is beneficial rather than using a fixed allocation — less overthinking, smarter resource use.

 
 Boris's setup
 "I use xhigh effort for most tasks, and max effort for the hardest tasks."
 

 
# set effort level
$ /effort

# the scale: low → medium → high → xhigh → max
# Speed ←————————————————————→ Intelligence
 

 
 Key detail most people miss
 Max applies to just your current session. All other effort levels (including xhigh) are sticky and persist for your next session too. This means you can safely crank to max for one hard debugging session without permanently changing your default.
 

 To steer thinking without changing effort: say "Think carefully and step-by-step before responding" for harder problems, or "Prioritize responding quickly rather than thinking deeply" to save tokens on simple tasks.

 
 
 View original post
 
 
 
 ← /focus
 /go →
 
 

 
 <div class="tab-content"

--- [6] (tab 6) ---
6
 /go — Verify, Simplify, Ship
 
 
 "Give Claude a way to verify its work. This has always been a way to 2-3x what you get out of Claude, and with 4.7 it's more important than ever."

 Boris's workflow these days: "Many of my prompts look like 'Claude do blah blah /go'."

 
 /go is a skill that has Claude:
 
 Test itself end to end using bash, browser, or computer use

 Run the /simplify skill

 Put up a PR

 
 

 Verification by domain: backend → make sure Claude knows how to start your server/service to test end to end. Frontend → use the Claude Chromium extension. Desktop apps → use computer use.

 "For long running work, verification is important because that way when you come back to a task, you know the code works."

 
 
 View original post
 
 
 
 ← effort
 4.6→4.7 →
 
 

 
 <div class="tab-content"

--- [7] (tab 7) ---
7
 What Changed from 4.6 — Three Shifts to Know
 
 
 If you're upgrading from 4.6, three behavioral changes matter. Don't assume your old habits carry over — Opus 4.7 thinks differently.

 
 1. Calibrated response length
 Shorter answers for simple queries, longer for open-ended analysis. If you want a specific length or style, say so explicitly in your prompt.
 

 
 2. Less automatic tool usage
 4.7 reasons more instead of immediately calling tools. If Claude isn't reaching for the right tools, provide explicit guidance describing when and why to use them.
 

 
 3. More judicious subagent spawning
 4.7 is more selective about delegation. For tasks like "refactor across 40 files," explicitly request parallel subagents. Anti-pattern: don't ask it to spawn subagents for refactoring a single visible function.
 

 Source: Anthropic blog post

 
 
 ← /go
 notifications →
 
 

 
 <div class="tab-content"

--- [8] (tab 8) ---
8
 Task Completion Notifications
 
 
 With auto mode + focus mode, you're spending less time watching Claude work. But you need to know when it finishes. Set up notifications so you don't have to keep checking back.

 
 Options
 
 Sound alert — ask Claude to play a sound when it finishes a task

 Stop hook — use a Stop hook to trigger a notification (Slack, system notification, etc.)

 iTerm2 notifications — enable native terminal notifications

 Recaps — when you do check back, recaps tell you what happened (tip 3)

 
 

 The workflow that pulls this all together: start Claude in auto mode with focus on. It runs autonomously, verifies its own work via /go, and notifies you when done. You review the recap and the PR. The future Boris described in Part 1 is here.

 Source: Anthropic blog post

 
 
 ← 4.6→4.7
 back to intro →
 
 
 

 
 
 
 <div class="tab-content active"

--- [0] (tab 0) ---



# CHAPTER 12: May ship week: Agent View + /goal
======================================================================

--- [1] (tab 1) ---
1
 Agent View — Many Agents, One List
 
 
 Boris: "The best way to level up from 1 agent => many agents. No more cycling between terminal tabs." Thariq's description: "kind of like tmux built for CC" — a native control plane for concurrent Claude Code sessions.

 
 How to run it
 Cat Wu and Thariq both recommend running it from a single high-level directory containing all your repos (Thariq uses ~/Projects). Every session launched under that root gets tracked.
 

 
# launch the control plane from your root code dir
$ claude agents

# from any cli session, hit <- to register it with the control plane
 

 
 What you see
 Sessions are grouped by status — needs input, working, completed. Each row shows the session name and a short description of what it's doing. Switch focus into one, answer its question, come back to the view.
 

 
 Operational tips from Dickson Tsai
 Two practical details: new sessions inherit the directory your cursor is on (so starting a session in the right repo is one keystroke), and renaming is critical for keeping the view scannable as sessions pile up. Use /rename or set up a UserPromptSubmit hook to auto-rename.
 

 This is the productized version of Part 1, Tip 1 — Boris's original "spin up 3-5 worktrees" pattern, but with a first-class control plane instead of manual terminal tabs and za/zb/zc aliases.

 Research preview. The Claude Code team is actively reading feedback — Thariq: "let me know if you have any feedback! we will read all of it and action."

 
 
 View Boris's original post
 
 
 
 ← intro
 /goal →
 
 

 
 <div class="tab-content"

--- [2] (tab 2) ---
2
 /goal — Keep Claude Working Until the Condition Is Met
 
 
 Surfaced in a May 12 ClaudeDevs thread, described as "shipped recently" — exact ship date isn't in the post and would need the changelog to confirm. /goal sets a completion condition. Claude keeps working until the condition is true; every time it tries to stop, the model checks the condition against the transcript. Not done, it keeps going. Done, you get a "Goal achieved" summary.

 
# set a completion condition
$ /goal all tests in test/auth pass and the lint step is clean
 

 
 How it works
 ClaudeDevs calls this the Ralph loop, built into Claude Code. Each stop attempt is intercepted; the model self-checks against your condition before exiting. The loop only breaks when the condition is satisfied.
 

 
 Companion tools
 
 /loop runs Claude on repeat. Good for iterative refactors, cleanups, or burning down a backlog.

 /schedule kicks off Claude on a cadence. Nightly test runs, morning triage, weekly cleanup.

 A Stop hook gives programmatic control over when Claude can finish. Run your test suite, hit a CI endpoint, gate on anything.

 Auto mode lets Claude work uninterrupted without permission prompts. Enable with shift+tab in the CLI or via the mode selector on desktop.

 
 

 The pairing with Part 12 Tip 1 is the launch story: agent view lets you run many sessions at once; /goal makes each session finish what it started. Boris's worktrees pattern (Part 1, Tip 1) plus auto mode (Tip 68) plus /goal approximates an autonomous fleet that doesn't need babysitting.

 
 
 @ClaudeDevs's May 12 thread
 
 
 
 ← agent view
 back to intro →
 
 
 

 
 
 <div class="tab-content active"

--- [0] (tab 0) ---



# CHAPTER 13: How To Use Skills
======================================================================

--- [0] (tab 0) ---



# CHAPTER 14: Install as a Claude Code Skill
======================================================================
