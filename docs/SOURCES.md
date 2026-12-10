# Sources

The pages the design relies on. S1 to S18 were read for version 1.1 on 21 November 2026; S7 and S8
were read again, and S19 to S25 added, for version 2.1 on 10 December 2026. Each entry says in a
sentence or two what was taken from it; the pages themselves are the authority, and they change.
[DESIGN.md](DESIGN.md) refers to these entries by number.

When the agent notes are refreshed, re-read S4 to S8, S13, S14 and S19 to S25, and update the dates
here. See [MAINTAINING.md](MAINTAINING.md#refreshing-the-agent-notes).

## How current models respond to prompts

| # | Source | What was taken from it |
|---|---|---|
| S1 | [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), Anthropic | Recent models over-apply forceful wording and tend to add unrequested files and abstractions. Explaining the reason behind a rule works better than a bare rule. Long tasks need state in files, progress notes and git checkpoints. Guidance on when to delegate. |
| S2 | [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5), Anthropic | Explicit instructions to verify again cause wasted effort and should be removed. The model delegates readily and needs to be told when delegation is worth it. It can widen a task, so scope should be stated. It works best with the whole specification up front. |
| S3 | [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2), Anthropic | Absolute words are treated as absolute, so rules should be scoped. Long tasks can end early unless the prompt says to keep going past ordinary obstacles. A delegation instruction should cover cost, when to delegate and how to brief. |

## Sub-agents

| # | Source | What was taken from it |
|---|---|---|
| S4 | [Create custom subagents](https://code.claude.com/docs/en/sub-agents.md), Claude Code docs | What a sub-agent receives (its task message, not the conversation) and returns (a summary). When to use one and when to stay in the main conversation. Running them in parallel, and isolating them in worktrees. |
| S5 | [Run agents in parallel](https://code.claude.com/docs/en/agents.md), Claude Code docs | The different ways to run several agents, and that `/batch` splits one large change across isolated sub-agents. |
| S6 | [Orchestrate subagents at scale with dynamic workflows](https://code.claude.com/docs/en/workflows.md), Claude Code docs | Asking for a workflow in plain words, what workflows are suited to, the advice to pilot on a small slice, and example wording for loops that stop after rounds with no progress. |
| S12 | [Building agents: when to fold subagents into your main agent loop](https://claude.com/blog/building-agents-when-to-fold-subagents-into-your-main-agent-loop), Anthropic | A single agent often does better than a multi-agent design. Hand-offs lose detail. Start from the simplest pattern that could work. |
| S13 | [Subagents](https://cursor.com/docs/subagents), Cursor docs | Cursor delegates by itself or by name, in the foreground, the background or in parallel, and token use grows with the number of sub-agents. |
| S14 | [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents.md), Codex docs | Codex spawns sub-agents when asked directly, and a good request says how to divide the work, whether to wait, and what to return. |

## Loops

| # | Source | What was taken from it |
|---|---|---|
| S7 | [Keep Claude working toward a goal](https://code.claude.com/docs/en/goal.md), Claude Code docs | How `/goal` works: a separate evaluator judges the condition from the conversation after each turn. How to write a condition: one measurable end state, a stated check and a cap on turns. |
| S8 | [Run prompts on a schedule](https://code.claude.com/docs/en/scheduled-tasks.md), Claude Code docs | The `/loop` syntax, that it lasts as long as the session, and the durable alternatives for recurring work. |
| S11 | [Loop engineering: getting started with loops](https://claude.com/blog/getting-started-with-loops), Anthropic | The kinds of loop the Claude Code team distinguishes, the importance of verifiable stop criteria and explicit caps, and the advice to choose the simplest mechanism that fits. |

## What a prompt needs most

| # | Source | What was taken from it |
|---|---|---|
| S9 | [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices.md), Claude Code docs | Give the agent a check it can run, and have it show evidence. Planning is overhead for small changes. After two failed corrections, start again with a better approach. A reviewer asked to find gaps usually finds some, so limit it to correctness and stated requirements. |

## Skills

| # | Source | What was taken from it |
|---|---|---|
| S10 | [Extend Claude with skills](https://code.claude.com/docs/en/skills.md), Claude Code docs | Where skills live, the keys an uploaded skill may carry, the guidance to stay under 500 lines, and that roughly the first 5,000 tokens of an invoked skill survive compaction. |
| S15 | [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude), Claude Help Center | How to upload a custom skill in the Claude apps. |
| S16 | [How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills), Claude Help Center | The zip has to hold the skill folder at its top level, and the folder name has to match the skill's name. |
| S17 | [Provision and manage skills for your organization](https://support.claude.com/en/articles/13119606-provision-and-manage-skills-for-your-organization), Claude Help Center | How an owner makes a skill available to a whole organisation. |
| S18 | The skill-creator skill, Anthropic, as installed in the Claude apps | Conventions for writing a skill: explain the reason, keep it lean, avoid shouted rules, show examples. The validation rules for the top of `SKILL.md`. The method for evaluating a skill with independent runs. |

## Running and watching sessions (version 2.1)

| # | Source | What was taken from it |
|---|---|---|
| S19 | The session tools of a Claude Code session in the Claude desktop app's Code tab (`start_session`, `list_start_targets`, `get_session`, `list_sessions`, `list_events`, `SendMessage`, `stop_session`) and its closing next-step box (`wrap_up`), as their definitions read in a session on 10 December 2026, and the app's instructions to that session about sessions it starts | Everything in the skill's desktop-app note: the three ways to start a session and which of them can be watched; "fresh" against "fork", and the 80-character minimum for the background; that the permission mode is inherited and cannot be raised; when the app continues the starting session (when the started one fails to start, or ends its first turn or a turn the starter's message began, and no other started session is still working) and that notes from turns the user drove there, or that were stopped or failed, wait for the starter's next turn; what "needs_input" means; that a cloud start never reports back; that messages to a session in another permission mode wait for approval; that a sent message is delivered, not necessarily read; that stopping a session interrupts its turn and leaves it open, and a queued message runs next; that a message is delivered at the session's next tool round, so it cannot answer a prompt the session is waiting on; that the next-step box holds one question with one or two reply buttons; that a folder passed to a start must be one `list_start_targets` lists; that `SendMessage` can subscribe once, with `notify_when_idle` and no message, to hear when a session on the same machine next goes idle. The public pages below do not describe the starter's side of this, so the definitions are the source. |
| S20 | [Use Claude Code Desktop](https://code.claude.com/docs/en/desktop.md), Claude Code docs | Sessions in the Code tab, running several in parallel, starting a suggested task in a separate session or here, and split view. The app notifies the user when a session finishes; a notification to the starting session is not described. |
| S21 | [Agent view](https://code.claude.com/docs/en/agent-view.md), Claude Code docs | Background sessions in the terminal: `claude --bg`, attaching, `claude logs` and `claude stop`. `/fork` copies the conversation, model and permission mode into a new session. A session started with `claude --bg` starts the way a new session in that folder would. |
| S22 | [Cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging.md), Claude Code docs | Sessions find each other with ListAgents and message each other with SendMessage; `notify_when_idle` asks for one notice when a session on the same machine goes idle; a cloud session cannot answer across machines.; a subscription made while that session is already idle sends its notice at once; a slash command inside a message is not run, and a message cannot answer a pending permission prompt. |
| S23 | [CLI reference](https://code.claude.com/docs/en/cli-reference.md), Claude Code docs | Starting a session with an initial prompt, `--bg`, and the values `--permission-mode` accepts. |
| S24 | [Permission modes](https://code.claude.com/docs/en/permission-modes.md), Claude Code docs | How auto mode is turned on, where it is available, and that a session started with `claude --bg` takes its mode from `--permission-mode` when given. |
| S25 | [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web.md), Claude Code docs | Cloud sessions run independently of the session or terminal that started them, and no channel back to that session is described. |

## Version 1.0

Version 1.0 of this skill is itself a source. It is kept unchanged in
[`archive/v1.0/`](../archive/v1.0/README.md).
