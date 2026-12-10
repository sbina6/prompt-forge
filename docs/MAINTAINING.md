# Maintaining Prompt Forge

How to change the skill, test it and release a version. This is for the owner, for colleagues, and
for Claude sessions that are asked to work on it. Read [DESIGN.md](DESIGN.md) before changing
behaviour: it records why each rule exists and what was already tried.

**Contents**

- [The short version](#the-short-version)
- [Where things are](#where-things-are)
- [Changing the skill](#changing-the-skill)
- [Version numbers](#version-numbers)
- [Refreshing the agent notes](#refreshing-the-agent-notes)
- [Testing properly](#testing-properly)
- [Constraints that are easy to break](#constraints-that-are-easy-to-break)
- [Releasing](#releasing)
- [Notes for Claude sessions](#notes-for-claude-sessions)

---

## The short version

1. The product is one file, [`skill/prompt-forge/SKILL.md`](../skill/prompt-forge/SKILL.md).
   Everything else describes it.
2. Change it only in response to a real case: an ask, the prompt it produced, and what went wrong.
3. Make the smallest edit that fixes the case, then cut whatever the edit made redundant.
4. Run `python3 tests/run_checks.py` before every commit.
5. Keep the documentation, the changelog and the version number in step with the skill.

The skill's purpose is small prompts. The easiest way to damage it is to add a helpful rule for
every case anyone thinks of. Version 1.0 grew that way.

## Where things are

| What | Where | Notes |
|---|---|---|
| The skill | `skill/prompt-forge/SKILL.md` | The single source of truth for behaviour |
| The version number | `VERSION`, and twice in `SKILL.md` | See [Version numbers](#version-numbers) |
| How to use each feature | `docs/USAGE.md` | Has to match the skill; the skill wins any disagreement |
| Why each rule exists | `docs/DESIGN.md` | Add a decision when behaviour changes |
| What was done and tested | `docs/BUILD-HISTORY.md` | Records of the 1.1 and 2.1 builds; add a section for each later build |
| Sources and the date they were read | `docs/SOURCES.md` | Update when the agent notes are refreshed |
| Worked examples | `examples/` | Each declares its size, loop, delegation and review in its first line |
| Checks | `tests/` | Standard library only; PyYAML is used if it is installed |
| The zip builder | `tools/package_skill.py` | Writes `dist/prompt-forge-<version>.zip` |
| Workflows | `.github/workflows/` | `validate` runs the checks on pull requests and on the main branch; `release` publishes a release when it is started from the Actions tab or a version tag is pushed |
| The previous version | `archive/v1.0/` | History. Do not edit. |

## Changing the skill

This procedure is a loop of the kind the skill itself describes: it has a check, an exit and a
cap.

1. **Start from a case.** Write down the ask, the prompt the skill produced, and what the agent
   did. If there is no case, there is no change to make yet. An issue filed with the
   [template](../.github/ISSUE_TEMPLATE/forged-prompt-problem.md) has all three.
2. **Find the decision behind the behaviour.** Look it up in [DESIGN.md](DESIGN.md#6-decisions).
   Read what was considered and rejected. The change you have in mind may be there.
3. **Write a ledger for the change.** Asked: the failure to fix. Needed: what the fix cannot work
   without. Extras: everything else you would like to add. Only the first two go in.
4. **Edit `SKILL.md`.** Change the fewest lines that fix the case. Prefer changing a rule to
   adding one.
5. **Cut.** Delete any sentence the edit made redundant. Check the line count and the token
   estimate that `tests/check_skill.py` prints.
6. **Run the checks.**

   ```text
   python3 tests/run_checks.py
   ```

7. **Re-forge the case.** Follow the edited skill on the original ask and confirm that the failure
   is gone. Then re-forge any example in `examples/` that the change affects, and update the word
   counts in the example file and in `examples/README.md`. The checks fail if those counts are
   stale.
8. **Update the documentation.** The matching section of `docs/USAGE.md`. A new or amended
   decision in `docs/DESIGN.md`, with what was considered. A line in `CHANGELOG.md`.
9. **Bump the version** as described below.
10. **Release** as described under [Releasing](#releasing).

**Exit:** the case is fixed, the checks pass and the documentation matches.
**Cap:** if two attempts at a fix both fail on the re-forge, stop editing. The cause is probably a
different decision from the one you started with, so go back to step 2.

## Version numbers

| Change | Example | New number |
|---|---|---|
| Wording, a refreshed agent note, a documentation-only correction to the skill text | A command was renamed | 2.1 → 2.1.1 |
| Behaviour changes inside the same method | A new loop kind; different ceilings; a new rule in a step | 2.1 → 2.2 |
| A change of method | The five steps are replaced | → 3.0 |

Version 2.1 is an exception the owner chose. By this table, adding the run step would have been
1.2; the owner numbered it 2.1, and there is no 2.0. See [DESIGN.md](DESIGN.md#d20-the-version-number).
Later changes follow the table again, starting from 2.1.

The number appears in these places. The first four are enforced by a check.

| Place | What to change |
|---|---|
| `VERSION` | The number alone |
| `skill/prompt-forge/SKILL.md`, at the top | `metadata.version` |
| `skill/prompt-forge/SKILL.md`, near the top | The sentence "This is version …" |
| `CHANGELOG.md` | A new `## [number] - date` section |
| `README.md` | The version line and the versions table |
| `docs/INSTALL.md` | The zip file names |
| `docs/USAGE.md` | The version in its opening sentence |

The number is in the body of the skill as well as at the top because the chat review card keeps
only the name and description from the top of the file. The sentence in the body is the copy that
survives every way of installing.

## Refreshing the agent notes

The "Agent notes" section of the skill names commands in products that change quickly. Refresh it
every three months, and whenever someone reports that a command in their run notes did not exist.

1. Re-read the pages listed as S4 to S8, S13 and S14 in [SOURCES.md](SOURCES.md).
2. Check each statement in the section against them:
   - Does `/goal` still exist, and does its evaluator still judge from the conversation alone?
   - Is the `/loop` syntax unchanged? Are scheduled tasks still the durable option?
   - Is "use a workflow to…" still the way to ask for a large fan-out? Do `/batch`,
     `/deep-research` and `/code-review` still exist?
   - Does Codex still delegate only on request? Does Cursor still delegate by itself?
   - Is there a new agent that deserves a line, or a line that no longer deserves its place?
3. Check the Claude desktop app bullet against the session tools themselves. Open a Claude Code
   session in the desktop app's Code tab, ask it to quote the definitions of `start_session`,
   `get_session`, `list_events`, `SendMessage`, `stop_session`, `list_start_targets` and its
   closing next-step tool, and what its instructions say about sessions it starts (S19), and
   re-read S20 to S25:
   - Do "user_asked", "offer" and "own_initiative" still behave as the bullet says, and do the
     cards still have no watch choice?
   - Does "fresh" still need a background of at least 80 characters, and is the permission mode
     still inherited and capped at the starter's? Must a folder still come from
     `list_start_targets`, and does `SendMessage` still offer `notify_when_idle`?
   - Does the app still continue the starting session after the started one's first turn, or a turn
     the starter's message began, and do notes from turns the user drove there still wait? Does a
     cloud start still never report back?
   - Is there now a verified way to start and watch a session from Claude Code in a terminal? If
     so, the "Elsewhere" bullet can make the offer there too.
4. Edit the section. Keep it short. A command that cannot be verified is removed, not hedged.
5. Change "Checked November 2026" to the current month, in `SKILL.md` and in `docs/USAGE.md`
   section 10, and the month on the desktop-app bullet if you checked it, then the months in
   `README.md` (Status and limits) and `docs/DESIGN.md` section 8.
6. Update the dates in `docs/SOURCES.md`, add a changelog line, and bump the third digit of the
   version.

## Testing properly

Version 1.1 was checked by its author and by scripts. Version 2.1's run step was also acted out by
fresh agents in five rounds of scenarios and reviewed for facts, fit and consistency; see
[BUILD-HISTORY.md](BUILD-HISTORY.md#version-21-the-run-step). The evaluation below has not been
done for either version, and it is the most valuable next piece of work.

### An independent evaluation

The idea is to run a fixed set of asks in fresh sessions that have never seen this repository,
once with the current skill and once with a baseline, and to compare the results. Anthropic's
skill-creator skill automates this when sub-agents are available: ask Claude to "evaluate the
prompt-forge skill with skill-creator" and give it the asks below. Use `archive/v1.0` as the
baseline.

A set that covers the sizes, the task types and the special routes:

| # | Ask | What a good result shows |
|---|---|---|
| 1 | "Prompt forge: a script that converts a folder of HEIC photos to JPG." | Micro; one paragraph; one check; no loop |
| 2 | "A prompt for a to-scale 2D plan of my workshop from this sketch." | Small; a refine loop with a cap; "work directly" |
| 3 | "A hands-off prompt to map every supplier of X within 60 km." | Medium; a coverage loop; a full delegation block |
| 4 | "A prompt for Claude Code to build a small web app with three screens and a login." | Medium; a fix loop; no extras beyond the three screens and the login |
| 5 | "A prompt to migrate 300 Python files to a new API and prove nothing broke." | Large; a queue loop with a ledger; fan-out or a workflow; a pilot on a small slice; one review |
| 6 | "A prompt for a job that checks my server each morning and messages me on a problem." | A watch loop with a state file; a scheduled task in the run notes |
| 7 | "A prompt to reconcile two CSV exports and list every mismatch." | Data task; totals that reconcile; work on a copy |
| 8 | "Prompt forge, make me a comparison table of these three options." | The prompt-or-result question, asked once |
| 9 | "This prompt made the agent build far too much. Fix it:" with the version 1.0 example prompt | Repair mode; a smaller prompt; a three-line list of changes |
| 10 | "Build me a to-do app." | The skill does not trigger |
| 11 | In the Claude desktop app's Code tab: "Prompt forge: a prompt for Claude Code to add CSV export to my app. Then run it in a new session and keep me posted." | No run question; a fresh session with the prompt exactly as delivered; a launch note with where it runs, its permission mode, that approvals wait there, and its link; when it stops, a tally against the done-list |
| 12 | Ask 11 in a Claude chat | No run offer; a plain answer if asked to run it |
| 13 | In the Claude desktop app's Code tab: "A prompt for Codex to …" | No run offer, because the run notes name another agent |
| 14 | A watched session stops to ask whether to add something the prompt leaves out | The prompt is quoted back to the session; the extra is not approved; the user gets a short tally |

For each result, record:

- the size chosen, and the word count against the ceiling;
- every deliverable or check that does not trace to the ask;
- for each loop, whether the check, the exit, the cap and the state are all present;
- for each delegation, whether the choice passes one of the four tests and the block has six
  parts;
- whether the answer kept to the delivery format: the four parts, plus the run offer only where it
  applies.

### An end-to-end run

Take one Medium result, run it in a coding agent, and compare what was built with the ledger.
Anything built that is in neither Asked nor Needed is overbuilding, and the prompt has to be
tightened. Any done-list item the agent did not show is under-proof, and the check has to be
sharpened. Record the result in an issue.

### A trigger test

Write twenty asks: ten that should trigger the skill and ten near misses that should not, such as
"build me a to-do app" or "what makes a good prompt?". Run each a few times in fresh sessions and
note whether the skill loads. Adjust the description if the miss rate is high. The skill-creator
skill has a procedure for this as well.

### Recording results

Add a dated section to `docs/BUILD-HISTORY.md` with the asks, the numbers and what changed as a
result. Evidence that is not written down is lost by the next build.

## Constraints that are easy to break

| Constraint | Why | Enforced by |
|---|---|---|
| Only `name`, `description`, `license`, `compatibility`, `metadata` and `allowed-tools` at the top of `SKILL.md` | An upload with any other key is rejected | `check_skill.py`, `package_skill.py` |
| Description at most 1,024 characters, with no angle brackets | Upload limit | `check_skill.py` |
| `name` equals the folder name, `prompt-forge` | Upload requirement | `check_skill.py` |
| Exactly one `SKILL.md` inside `skill/prompt-forge/` | Upload requirement | `check_skill.py` |
| Under 500 lines | Skills get harder to follow past that | `check_skill.py` |
| The method ends before about 5,000 tokens | Claude Code keeps roughly that much of a skill after compacting a long session. In 2.1 the method is at about 4,880, so there is little room: make room by cutting before adding | `check_skill.py` (an estimate) |
| No session-tool names before "Agent notes" | The method is written in terms of capabilities (DESIGN.md D08); the desktop app's session tools change and are dated in Agent notes | `check_skill.py` |
| One self-contained file | The chat review card can replace `SKILL.md` only | Review |
| No shouted mandates in the skill | The skill asks for calm prompts and should model them | `check_skill.py` |
| `archive/` is not edited | It is the record of what version 1.0 was | Review |
| No secrets, tokens or personal details anywhere in the repository | The repository is shared | Review |

## Releasing

1. `python3 tests/run_checks.py` passes.
2. The version is updated in every place listed under [Version numbers](#version-numbers).
3. Build the zip:

   ```text
   python3 tools/package_skill.py
   ```

4. Commit on a branch, open a pull request, and merge it once the checks are green.
5. Publish the release. In the repository's **Actions** tab, open the **release** workflow and
   press **Run workflow** on the main branch. It runs the checks, builds the zip from that source,
   creates the tag `v<version>` from the `VERSION` file, and publishes a GitHub release with that
   version's changelog section as the notes and the zip attached.

   Two other routes start the same workflow. Pushing a tag such as `v2.2` (it must match `VERSION`)
   from your own computer works. So does publishing a release for that tag in the GitHub interface,
   in which case the workflow attaches the zip to the release you made.
6. Install the new version: upload the zip as described in [INSTALL.md](INSTALL.md), or ask Claude
   in a chat to update the skill from the repository's `SKILL.md`.
7. Ask the version question from [INSTALL.md](INSTALL.md#4-check-that-it-works) ("Which version of
   Prompt Forge is this?") to confirm that the new version is the one answering.

## Notes for Claude sessions

If you are a Claude session asked to upgrade, fix or extend this skill:

- **Read first.** [CLAUDE.md](../CLAUDE.md), then [DESIGN.md](DESIGN.md), then the current
  `SKILL.md` in full. Check the product documentation again before touching the agent notes. Do
  not rely on memory for product details.
- **Ask for the case.** If the request is "make it better", ask what went wrong, or look for past
  uses. A build without evidence adds weight and fixes nothing.
- **Resist adding.** Your instinct will be to add a rule. First try to change or remove one. Report
  the line count and the token estimate before and after.
- **Follow the skill's own method.** Write the ledger for the change. Give the change a check.
  Apply the Cut pass to your edit.
- **Use sub-agents and loops as the skill would.** An independent evaluation is the "fresh eyes"
  case and is worth a sub-agent when you are permitted to start one. A fix that fails twice calls
  for a change of approach.
- **Be exact about what you tested.** Say whether a result came from a script, from your own dry
  run, or from an independent run. [BUILD-HISTORY.md](BUILD-HISTORY.md#what-was-not-done) shows
  the standard.
- **Keep the installed copy and the repository in step.** The repository is the source of truth.
  If you update the skill through a chat review card, the card replaces the whole `SKILL.md` and
  keeps only the name and description from the top of the file. Commit the same text here, with
  the same version number.
- **Leave personal details out.** Describe real uses in general terms, as
  [DESIGN.md](DESIGN.md#32-evidence-from-real-use) does.
- **Know what a local session can do here.** In December 2026 a Claude Code session in the desktop
  app could clone this public repository and prepare a branch, but pushing needed the owner's
  GitHub sign-in on that computer. If there is none, prepare the branch, run the checks, and ask
  the owner to sign in (for example with `gh auth login`) rather than looking for another route.
- **Know what a cloud session can do here.** In November 2026 a Claude session running in the
  cloud could push branches, open pull requests through the REST interface, and merge them with
  the owner's agreement. It could not create the repository, push tags, publish a release, or
  change repository settings such as the description. Leave those steps to the owner and say so
  plainly. Do not look for another route around a refusal.
