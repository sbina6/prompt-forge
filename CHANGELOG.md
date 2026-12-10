# Changelog

Every notable change to Prompt Forge. The rules for version numbers are in
[docs/MAINTAINING.md](docs/MAINTAINING.md#version-numbers), and the reasons behind the changes are
in [docs/DESIGN.md](docs/DESIGN.md).

## [2.1] - 2026-12-10

Prompt Forge can now run the prompt it wrote. Where the session can start another one, it offers to
start the prompt in a new session, left to run or watched, and when it watches it checks the
session's work against the prompt's done-list when it stops and whenever you ask.

### Added

- **Run offer.** When the session can start a session you can open, in the agent and folder the run
  notes name (or its own folder when the work belongs there), the answer ends with one line
  offering to start the prompt in that folder and permission mode, left to run or watched. In the
  Claude desktop app's Code tab it can be the closing question with two buttons. If you have
  already said how to run it ("…then run it and keep me posted"), there is no question. A repaired
  prompt gets the same offer, with a reminder that a rerun repeats what the last run already did.
- **Launch.** The new session starts fresh, with the prompt exactly as delivered and its
  attachments, never with the conversation the prompt was forged in, so the extras under Left out
  stay out. Anything that exists only in the chat you are asked to save into the folder first. You
  are told where it runs, in which permission mode, and that its approvals wait for you there.
- **Watching.** The forging session looks when the session stops or when you ask, never on a timer.
  It treats the session's report as a claim, marks each done-list item shown (only when it saw all
  of it: the command's output, or a file or diff it read), claimed or open, looks at the result or
  diff before calling it done, and reports verdict first, with what the session is working on while
  it runs. It points a session that stops early back to the prompt, at most twice without progress,
  and never past an ask-first item, the prompt's own cap or anything you told the session yourself.
  Questions the prompt does not answer, every approval and any failure come to you; your replies go
  back in your own words, except for a prompt the session is waiting on, which you answer there.
  When it sends you to type something in the run yourself, it asks, once you have, to hear when
  that turn ends. It does none of the work and adds nothing the prompt left out.
- **Agent notes** for the Claude desktop app's session tools, checked against their definitions and
  the app's own instructions in December 2026, and for agents that cannot start a session.
- **Checks.** The run step's key sentences are guarded, and none of the desktop app's session tools
  may be named before "Agent notes".
- **Documentation.** A usage section on running the prompt, decision D21 with the alternatives that
  were turned down, sources S19 to S25, new evaluation asks, and a build record for this version.

### Changed

- **Delivery format.** A fifth part, conditional: the run offer.
- **The maintainers' pointer** moved from the version paragraph near the top to the end of the
  skill, to leave more room in the method's token budget.
- **The version check** accepts real numbers such as 2.1 and still flags a bare "v2".
- **Tooling.** `tests/run_checks.py` flushes its headers, so they appear in order in CI logs, and
  the guides use `python3`.

### Known limits

- The run step was checked by scripts, acted out by fresh agents in five rounds of scenarios, and
  reviewed for facts, fit and consistency. It has not yet been tried in a real watched run under
  its final wording. See [docs/BUILD-HISTORY.md](docs/BUILD-HISTORY.md#version-21-the-run-step).
- Claude Code in a terminal gets no run offer yet. It can start background sessions, but a way to
  start and watch one from inside a session has not been verified.
- Cloud sessions can be left to run but not watched, because they never report back.
- The method is now about 4,880 of its roughly 5,000 tokens, and the file 495 of 500 lines.

The owner chose the number 2.1. There is no 2.0; see
[docs/DESIGN.md](docs/DESIGN.md#d20-the-version-number).

## [1.1] - 2026-11-21

A rebuild of the skill around one idea: current agents do everything a prompt says, so the prompt
should be the smallest one that still gets the result proven.

### Added

- **Route step.** Settles whether the user wants a prompt or the result, whether the prompt is new
  or needs repair, and which agent will run it.
- **Scope ledger.** Everything is sorted into Asked, Needed and Extras. Only the first two go into
  the prompt; the best extras are offered in a line each.
- **Micro size, and word ceilings for all four sizes:** 150, 350, 800 and 1,600 instruction words.
- **Six loop kinds:** fix, refine, queue, coverage, long-run and watch. Each loop names its check,
  its exit, its cap and where its state lives.
- **Sub-agent delegation.** Four tests for when it pays off, a six-part delegation block, a
  sequential fallback, and a "work directly" line for small jobs.
- **Six task types.** Software, research and sourcing, design and CAD, documents and skills, data,
  and recurring automation, each with its proof of done.
- **Prompt repair.** A table of seven symptoms with their usual cause and fix.
- **A self-test.** The skill reads its own draft as the receiving agent, and gives large prompts to
  a fresh sub-agent for a cold read, for at most two rounds.
- **Agent notes** for Claude Code, Codex, Cursor and Claude chat, dated November 2026, with
  optional commands such as `/goal` and `/loop` offered in the run notes.
- **Named inputs.** Values only the user has are requested by the agent and never invented; real
  secrets stay out of the prompt.
- **A version stamp** in the skill file.
- **This repository:** usage guide, design notes, build history, maintenance guide, examples,
  checks, a zip builder, and workflows that run the checks and publish each release.

### Changed

- **One self-contained file.** The skill no longer depends on reference files.
- **A three-part spine.** Every prompt has a Goal, a Done-when list and Boundaries. The four-part
  "non-negotiable spine" is gone.
- **Verification.** The prompt gives the agent a check it can run and does not stack further
  verification on top. An independent review appears only in Large prompts or where a wrong result
  is costly, and its brief is narrow.
- **Tone.** Calm wording with reasons, and scoped rules in place of blanket bans.
- **Questions.** At most three, in one batch, and only when the answer changes what gets built.
- **Delivery.** One line, the prompt in a copyable block, run notes of at most five lines, then
  assumptions and left-out extras.
- **Triggers.** The skill now covers any task handed to an agent, not only software, and
  recognises its own name as dictation writes it.

### Removed

- Compulsory reading of `references/anatomy.md` and `references/example.md`.
- The default project harness: memory file, settings file, hooks, custom agents and project
  skills. It is now added only for work that spans sessions, or on request.
- Test-first as a default.
- References to a specific to-do tool and to model aliases, and the instruction to swap in the
  run date.
- The closing menu of variants.

### Fixed

- Prompts that made agents build and verify far more than was asked.
- Asks outside software, which the skill used to declare out of scope.
- Loops with no clear exit.
- Requests for a result that were answered with a prompt.

### Known limits

Version 1.1 was checked by scripts and by four dry runs written by its author. It has not yet
been evaluated by independent runs. See
[docs/BUILD-HISTORY.md](docs/BUILD-HISTORY.md#what-was-not-done).

## [1.0] - 2026

The original version. The exact release date was not recorded.

- Produced "build prompts" for software projects in three moves: Understand, Forge, Deliver.
- Used a fixed four-part spine, a palette of 15 sections and a worked example held in two reference
  files.
- Recommended an independent verifier sub-agent.

Archived unchanged in [`archive/v1.0/`](archive/v1.0/README.md).
