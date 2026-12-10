# Build history

This is the account of the work on each version, in the order it happened: what was asked, what
was examined, what was read, how the draft changed, how it was checked, and what was not done. The
reasons behind the design are in [DESIGN.md](DESIGN.md). This file is the record of the process, so
that the next person or the next Claude session can repeat it, improve on it, or see where it was
weak. Version 1.1 comes first; [version 2.1](#version-21-the-run-step) follows it.

## How version 1.1 was made

| | |
|---|---|
| Date | 21 November 2026 |
| Built by | Claude (Fable 5.2), working with the owner of the skill in a Claude chat |
| Starting point | Version 1.0, as installed in the owner's account |
| Result | Version 1.1: one `SKILL.md` of 438 lines, plus this repository |

**Contents**

- [The request](#the-request)
- [Step 1: Audit](#step-1-audit)
- [Step 2: Research](#step-2-research)
- [Step 3: First draft](#step-3-first-draft)
- [Step 4: Revisions](#step-4-revisions)
- [Step 5: Dry runs](#step-5-dry-runs)
- [Step 6: Mechanical checks](#step-6-mechanical-checks)
- [Step 7: Delivery](#step-7-delivery)
- [Step 8: The repository](#step-8-the-repository)
- [What was not done](#what-was-not-done)
- [What to do differently next time](#what-to-do-differently-next-time)
- [Version 2.1: the run step](#version-21-the-run-step)

---

### The request

The owner asked for the skill to be upgraded and named three things: look at its limitations; it
sometimes overdoes things; and it does not use sub-agents or loops when they are needed.

A second request followed: put the result on GitHub with full documentation for the owner, for
colleagues and for future Claude sessions, explain in detail how it was built and why, and number
the release 1.1.

### Step 1: Audit

**The files.** All three files of version 1.0 were read in full: `SKILL.md` (1,911 words),
`references/anatomy.md` (1,822 words) and `references/example.md` (1,200 words). Because the skill
told Claude to read both reference files before every forge, all 4,933 words were in play each
time.

A search for the wording that drives behaviour found the maximal framing described in
[DESIGN.md](DESIGN.md#31-evidence-in-the-files): "single best possible", "most advanced",
"non-negotiable", "make skipping impossible" and "read it now".

**The skill's own example.** The worked example in `references/example.md` was measured against
the brief it claimed to answer. The prompt was 519 words and contained eight items the brief never
mentioned.

**Real use.** Five earlier conversations in which the owner used the skill were reviewed. In one
the skill declared itself out of scope, in one it contributed nothing, in one it was heavy but
sound, in one the output was rejected and rebuilt, and in one a request for a single drawing
produced a 2,000-word specification. The cases are tabulated in
[DESIGN.md](DESIGN.md#32-evidence-from-real-use).

**What the audit changed.** Before it, "overdoing" could have meant long answers. After it, the
cause was specific: nothing in version 1.0 tied a deliverable to the ask, and the compulsory
reading primed heavy output. That pointed at a mechanism, the scope ledger, and not at a stronger
request to be brief.

### Step 2: Research

The owner's second and third points concern features of agent products that change every few
weeks, so nothing about them was taken from memory. Eighteen sources were read on the day; they are
listed with links in [SOURCES.md](SOURCES.md). The main lines of enquiry:

| Question | Where the answer came from |
|---|---|
| How do current models react to forceful prompts, long verification instructions and open scope? | Anthropic's prompting guides, including the pages for the newest models |
| When do sub-agents help, what do they receive, and what do they cost? | The sub-agent documentation for Claude Code, Cursor and Codex, and Anthropic's article on when not to use them |
| What kinds of loop exist, and what makes one stop correctly? | Anthropic's article on loops, and the Claude Code pages on `/goal`, `/loop`, scheduled tasks and workflows |
| What does a prompt need most? | Claude Code's best-practice guide: a check the agent can run |
| What limits apply to a skill file? | Claude Code's skills documentation and Anthropic's skill-creator skill |

Two findings reshaped the plan.

1. **The heavy style of version 1.0 is now counter-productive.** It was written for models that
   had to be pushed. The current guidance says to remove stacked verification and soften forceful
   wording, because recent models over-apply both. So the overbuilding was not only a matter of
   length. The style itself had to change.
2. **Loop commands cannot live inside a prompt.** `/goal` and `/loop` are typed by the user, in one
   product. So loops had to be written into the prompt in plain words that work anywhere, with the
   commands offered separately in the run notes.

### Step 3: First draft

The first draft was written as one file in five steps: Route, Scope, Size, Shape, Write. Three
structural choices were made before any text:

- **One file.** The chat review card can replace `SKILL.md` only
  ([D01](DESIGN.md#d01-one-self-contained-file)).
- **Tables for anything the reader scans.** The sizes, the task types, the loops and the repair
  symptoms are tables.
- **A reason attached to every rule.** Anthropic's skill-writing guidance says a model follows an
  explained rule better than a bare one. Each loop part, for example, is listed with the failure
  it prevents.

The first draft was 425 lines.

### Step 4: Revisions

The draft was read again as a fresh reader would read it, and against the old file, and it changed
in these ways.

| Change | What prompted it |
|---|---|
| The parallel-tracks test went from "three or more chunks" to "two or more sizeable chunks" | One of the skill's own examples delegated two tracks, which contradicted the rule. Size and independence matter more than the count. |
| The self-read was extended from Large prompts to Medium ones | A dry run showed the self-read catching real problems in a Medium prompt (see Step 5) |
| The two complete examples gained a line showing the ask | The Micro example included a dry-run flag with no ask in sight, which made an extra look standard |
| A sentence was added on things the agent cannot see: sketches, files, earlier chat | In one reviewed use, the forging session solved the layout itself because the receiving agent would not have seen the sketch |
| "Real secrets stay out of the prompt" was added | Named inputs often are secrets |
| The trigger description gained "prompt fort" | Dictation writes the skill's name that way |
| Tappable choices for questions, and units, currency and locale under Context | Both were in version 1.0 and worth keeping. They were found when the old file was compared once more before delivery. |
| Wordier passages in the Route step and the agent notes were tightened | The skill's own Cut pass, applied to the skill |

### Step 5: Dry runs

Four asks were run through the draft by following the skill by hand: a tiny script, a research
sweep, an unattended app build, and the brief from the version 1.0 example. The four results are
in [`examples/`](../examples/README.md).

| Ask | Size | Words | Loop | Sub-agents |
|---|---|---|---|---|
| A script that converts HEIC photos to JPG | Micro | 97 | none | none |
| A directory of every tool and workshop supplier in a city | Medium | 554 | coverage | four parallel tracks |
| A home maintenance tracker, left to run unattended | Medium | 768 | fix and long-run | none for the build; one review at the end |
| A folder organiser that never loses a file (the version 1.0 brief) | Small | 293 | fix | none |

**The before and after.** On the same brief, version 1.0's prompt was 519 words with eight
unrequested items, and version 1.1's was 293 words with none. The safety requirement was not
weakened. It became a comparison of file counts and checksums that the agent has to show.

**What the self-read caught.** The app-build prompt was read as the receiving agent would read it,
using the five questions from the skill's Test step. It found two faults:

- The done-list asked for backup and restore instructions in the readme. Nobody had asked for
  them. It was an extra that had slipped past the ledger, and it was cut.
- The requirements said car maintenance is due by kilometres or months, and gave the agent no way
  to learn the odometer reading. The agent would have had to invent one. The requirement was
  completed.

This is the evidence behind extending the self-read to Medium prompts.

**The limit of these runs.** The same session wrote the skill and ran it, with the reasoning behind
every rule fresh in its context. An independent run would not have that advantage. These runs show
that the rules can be followed and that the sizes are achievable. They do not show how a fresh
session behaves.

### Step 6: Mechanical checks

Scripts were written to check what can be checked without judgment. They are in
[`tests/`](../tests), and a workflow runs them on every pull request and on every push to the main
branch.

| Check | What it guards |
|---|---|
| The top of the file parses, and holds only keys an upload accepts | An install that fails |
| The description is at most 1,024 characters and has no angle brackets | An install that fails |
| The version matches in `VERSION`, in the metadata and in the body, and the changelog has an entry | Version drift |
| The file is under 500 lines, with balanced code fences and no stray whitespace | A file that is hard to follow or renders badly |
| The method ends before an estimated 5,000 tokens | Losing the method when a long session is compacted |
| The examples inside the skill fit their own sizes | A skill that breaks its own rules |
| No shouted mandates | The tone the skill asks for |
| The ledger, the four sizes, the six loops, the four loop parts, the four delegation tests and the six-part block are all present | An edit that silently removes a feature |
| Each prompt in `examples/` fits its size, has its sections and its done-list, and has every part of any loop or delegation block it declares | Examples that drift from the rules |
| The word counts quoted in the documentation match the files | Stale numbers |
| Every relative link and anchor in the documentation resolves | Broken documentation |

One more check was made by hand for the delivery. The text passed to the review card was written
to a file first and compared byte for byte with the validated skill file.

### Step 7: Delivery

The skill was delivered as a review card in the chat, which the owner saves to replace the
installed version. The card first refused the update because it required the current file to be
shown in the conversation. That prompted one more comparison with version 1.0, which is where the
last two items in the revision table came from.

### Step 8: The repository

The repository was built in the same session. The owner created the repository, because the
session was not permitted to create one. The work was done on a branch and proposed as a pull
request, because the repository already had a first commit on its main branch.

The release was renumbered from the working label to 1.1 at the owner's request
([D20](DESIGN.md#d20-the-version-number)). Version 1.0 was archived unchanged.

Two workflows were added. One runs the checks on every pull request and on the main branch. The
other publishes a release, building the zip from the source being released so that the download
always matches the tag. It is started from the Actions tab or by a version tag.

The session was allowed to push branches and to merge the pull request once the owner agreed. It
was not allowed to push tags or to change repository settings, so publishing the release and
setting the repository description were left to the owner.

### What was not done

- **No independent evaluation.** The standard method for testing a skill is to run a set of asks
  in fresh sessions, with and without the skill, and compare the results. It was not run. The
  session was not asked to start sub-agents for its own work, and it did not start any.
- **No end-to-end runs.** None of the four prompts was executed by a coding agent.
- **No trigger test.** The description was not measured against asks that should and should not
  trigger the skill.
- **No comparison across agents.** The notes for Cursor and Codex come from their documentation.
  Nothing was run in either.
- **A small sample.** Four dry runs cover three of the four sizes and two of the six task types.

Each of these is a task for the next version. [MAINTAINING.md](MAINTAINING.md#testing-properly)
describes how to do them.

### What to do differently next time

1. **Run the independent evaluation before releasing.** It is the largest gap.
2. **Save the failing cases as they happen.** This build had to reconstruct five uses from old
   conversations. An issue filed at the time, with the ask, the prompt and the outcome, would be
   better evidence.
3. **Execute at least one Medium prompt end to end**, and compare what the agent built with the
   ledger.
4. **Re-read the product documentation first.** The agent notes were correct on the day and will
   not stay that way.

## Version 2.1: the run step

| | |
|---|---|
| Date | 10 December 2026 |
| Built by | Claude (Opus 5.5), in a Claude Code session in the Claude desktop app's Code tab, working with the owner and running its own sub-agents through workflows |
| Starting point | Version 1.1 from this repository. The installed copy differed only in how the top of the file was formatted. |
| Result | Version 2.1: the run step, two new checks, and this documentation. `SKILL.md` went from 438 to 495 lines. |

### 2.1: the request

The owner had just used the skill, in the desktop app, to forge a Large prompt. They then asked, in
a separate message, for the prompt to be started in a new session and for the forging session to
check on it and report progress. The skill had no step for that, and the forging session
improvised (the case is in [D21](DESIGN.md#d21-running-the-prompt-from-here-left-to-run-or-watched)).
The owner then asked for the behaviour to be built into the skill: it should be able to ask whether
to run the prompt as a new session, or as a new session that it checks on and reports progress
from. They also asked for everything to be documented here and for the number 2.1.

### 2.1: step 1, scouting

The repository was cloned and read in the order [MAINTAINING.md](MAINTAINING.md#notes-for-claude-sessions)
asks: `CLAUDE.md`, `DESIGN.md`, `SKILL.md` in full, the usage guide and the checks. The baseline was
438 lines and about 4,496 estimated tokens before "Agent notes", so the method had about 500
tokens of room. One problem turned up at once: the check for leftover "v2" labels from the 1.1
build matched "version 2.1" as well. Its pattern was narrowed to bare "v2" and "version 2".

### 2.1: step 2, a judged design panel

One workflow ran seven sub-agents in about 46 minutes.

- **Three designers**, each from a different angle, wrote complete edits to `SKILL.md`: the smallest
  change (about 244 added method tokens), reliable supervision (about 408) and the ask and the
  launch (about 391).
- **A documentation agent** checked 27 statements about Claude Code against code.claude.com. 23
  were confirmed. Four were not documented, among them how the desktop app tells the starting
  session that a started one has stopped. For those, the app's own tool definitions are the source
  (S19 in [SOURCES.md](SOURCES.md)).
- **Two judges** scored all three designs, one for fidelity to the skill's principles and one for
  whether the mechanics would work with the real tools. They picked different winners: the smallest
  change and reliable supervision. Between them they listed 32 defects that any final design had to
  avoid and 22 ideas worth grafting from the runners-up.
- **A synthesizer** merged the smallest-change design with the grafts and fixed the listed defects,
  through twelve drafts on a scratch copy of the repository, where every check passed.

The main choices came out of this step: the offer as a fifth, conditional part of the delivery; a
fresh session with the prompt exactly as delivered; no appended keep-going line; watching that looks
only when told or asked; and the tool names kept in the agent notes.

### 2.1: step 3, applying it

The synthesized edits were applied with two changes in wording: who restarts a failed run, and the
desktop app's next-step buttons as a way to make the offer. Two checks were added: the run step's
key sentences must be present, and no product tool may be named before "Agent notes".

### 2.1: step 4, cold tests and reviews, round 1

One workflow ran twelve sub-agents in about 23 minutes.

- **Eight scenario agents** read only `SKILL.md`, never the documentation, and wrote down every tool
  call and message they would make. The scenarios were a delivery with no mention of running; "then
  run it and keep me posted"; a Claude chat with no session tools; a prompt written for Codex; a
  watched session that stops early and asks about an extra; one that stops at an ask-first item;
  one that fails; and "how's it going?" mid-run.
- **A grader** scored 33 expectations: 32 passed. The failure was real: the text never said what
  counts as "shown", and one agent marked "the existing tests pass unchanged" as shown without
  looking at the diff. Another agent read the same sentence the other way.
- **Three reviewers**, for facts, for the skill's principles and for the owner's request, reported
  19 findings, one of them high. All 19 were accepted, as 17 distinct changes:
  - The offer names its route in the agent notes, so a compacted session makes no offer instead of
    improvising one.
  - The folder: the offer names the folder the run notes name, this folder when they name none, and
    the session starts there.
  - A permission prompt cannot be answered by a message, so the user is sent to the session.
  - The watcher never nudges against something the user told the session directly.
  - After a compaction, the watcher re-reads the prompt at the start of the session's transcript.
  - A repaired prompt gets the offer too, with a note that a rerun repeats what the last run did.
  - In the agent notes: the background gives the goal and says the prompt is complete, instead of
    restating its rules; chat-only attachments are saved into the folder first; a watched run's
    launch message says the user can ask how it is going at any time; only a local start inherits
    the mode; messages wait for approval
    whenever the modes differ, not only when raised; a new worktree is cut from the base branch; a
    second run in a busy folder is flagged; the app wakes the starter only when no other started
    session is still working; `wake_when_done` adds nothing to a normal start; stopping a session
    leaves a queued message to run next; and the terminal note says exactly which part is
    unverified.
- **The "shown" fix:** an item is shown only when the watcher saw its output, file or diff itself.

The method grew to about 4,876 estimated tokens. One sentence that matters only at launch, when the
agent notes are certainly in context, moved there, bringing it back to about 4,854.

### 2.1: step 5, cold tests and a fact re-check, round 2

One workflow ran nine sub-agents in about 15 minutes, against the text as revised in step 4.

- **Seven scenario agents**, again reading only `SKILL.md`: the offer when the run notes name this
  folder; "then start it in a new session and keep me posted"; run notes that name another folder;
  a watched session that stops early and offers an extra; a session the user paused themselves by
  typing in it; a permission prompt waiting in the session; and a repaired prompt.
- **A grader** scored 23 expectations: 22 passed. The failure was the same rule as in round 1, in a
  new form. One watcher marked "the existing tests pass unchanged" as shown because the session's
  transcript showed which files it edited, without reading the diff; another watcher, on the same
  sentence, left the item open until it had read the diff. The definition was narrowed to what the
  watcher saw itself: a command's output, or a file or diff it read. A transcript that shows an
  edit being made does not show that the edit is right.
- **A fact-checker** compared the revised agent notes and run paragraphs with the tool definitions
  and the documentation notes. Of its four findings, three changed the text:
  - The exception for permission prompts was too narrow. A message reaches a session only at its
    next tool round, so it cannot answer any prompt the session is waiting on, an approval or a
    question. The rule now covers both.
  - A new worktree is only usually cut from the base branch; the tool's definition gives
    fallbacks. The sentence now says "usually".
  - The user can stop a sub-agent by stopping the turn it runs in. The reason a sub-agent is no
    stand-in is now that the user cannot open it as a session or talk to it.
  - The fourth finding, that the next-step box with two buttons was unsupported, came from a gap in
    what the checker was given: the box is defined by the app's own closing tool. Its definition
    was added to S19 in [SOURCES.md](SOURCES.md), and the text was kept.
- **Two observations** fell outside the run step and were left alone: one agent relabelled "Left
  out" in its delivery, and in the repair scenario the scenario itself fixed the repair, so the
  agent did not reach for the symptom table's loop.

### 2.1: step 6, re-checks and a full re-run (round 3)

- **A targeted re-check** (2 sub-agents, about 6 minutes) gave a fresh watcher read access to the
  folder, in the scenario where the "shown" rule had failed. It read the diff itself before
  marking "the existing tests pass unchanged" as shown: 4 of 4.
- **A full re-run of round 2** (9 sub-agents, about 17 minutes) repeated all seven scenarios and
  the fact check against the revised text. It was meant to repeat only two scenarios, but the
  script ignored the arguments that would have narrowed it, so it served as a regression round.
  All 23 expectations passed.
- Its grader found a slip of the editing scripts: two bullets in the agent notes had doubled list
  markers. Both were fixed.
- The grader and the fact-checker both questioned the rule for when the app wakes the forging
  session. The skill had applied the exceptions in the `wake_when_done` definition to every stop,
  while the definition can be read as applying them only to a start that fails. The rule was
  rewritten from the app's own instructions to the session, now part of S19: the app continues the
  starting session when the started one fails to start, or ends its first turn or a turn the
  starter's message began; notes from turns the user drove there, or turns that were stopped or
  failed, wait for the starter's next turn. The reason for not using the app's cards was softened
  in the same way: neither kind has a watch choice, and a session the user starts by clicking may
  not report back.

### 2.1: step 7, situations not yet tested (round 4)

One workflow ran eleven sub-agents in about 17 minutes.

- **Four new scenarios**, each with its own grader: an ask-first question at the end of a turn,
  relayed to the user and answered back in their words; a session blocked on a question the prompt
  already answers; a turn the user drove in the session; and a clean finish. All 16 expectations
  passed. Two grader notes changed the method's wording. The rule for a prompt waiting in the
  session now comes before the rule for quoting the prompt back, so a question the session is
  blocked on goes to the user even when the prompt answers it. And "asked how it's going, look once
  and send it nothing" became "take one look and ask it nothing": a status check never asks the
  session for its status, and it no longer blocks the watch rules.
- **A documentation-consistency critic** reported 29 findings, none high. Among them: the usage
  guide promised a report at every stop, which the skill tells the watcher not to promise; the
  README said "four things" above a five-item list and still called the repository private,
  though it is public; the maintainers' version table sent a change of method to 2.0; several
  places put the version sentence in the skill's "first paragraph", while it is the fourth; the rule
  on tool names claimed more than its check enforces; and the guides used `python`, which macOS
  does not provide. All 29 were fixed.
- **An owner-fit reviewer** judged that the release fits the request and found seven gaps. The main
  one: once the user types in the started session, as the skill itself asks them to for a secret,
  the app no longer tells the watcher when that turn ends, so a watched run could finish unchecked.
  The fix comes from the `SendMessage` definition: the watcher subscribes once, with
  `notify_when_idle`, to hear when that turn ends. The other six led to: a folder the app has never
  opened is opened by the user first, since the app may never report on it; a `/goal` line only
  when the run is left alone, because turns it starts do not reach the watcher; reports that say
  what the session is working on while it runs, not only an end-state tally; the permission mode
  named in the offer, so the user can change it first; a warning that a message queued in the
  session still runs after a stop; and "this folder only if the work belongs in it", so a new
  project does not start inside an unrelated repository.
- **A fact-checker** given the exact definitions reported three findings, all applied. A folder
  passed to a start must come from `list_start_targets`, which lists only the folders the app
  offers, so the skill now asks the user to open any other folder in the app first. The wake rule
  now says "usually" and "once you're idle", since the app names further cases where notes wait.
  And `wake_when_done` is set when watching, because it adds a wake-up if the session never gets
  its task.
- These fixes added lines, so wording elsewhere in the agent notes was tightened to keep the file
  at 495 lines.

### 2.1: step 8, the rules changed in step 7 (round 5)

One workflow ran nine sub-agents in about 24 minutes.

- **Six scenarios** on the rules changed in step 7: an offer from a session in default mode; a
  folder the app does not list; a watched launch whose run notes carry a `/goal` line; a secret the
  user types in the session; a mid-run status check; and stopping a run while a nudge is queued.
  All 22 expectations passed. The grader's notes led to three wording changes: the offer goes in
  words or in the next-step box, not both; an item is shown only when the watcher saw all of it, not
  one part of it; and the launch note names the mode, as the offer does.
- **A fact-checker** compared the final text with the definitions and with the live documentation
  pages, and found four problems, all fixed:
  - A subscription made while the session is already idle sends its notice at once. The skill had
    the watcher subscribe exactly then, when it sends the user off to type a reply, so the notice
    would have been spent before the user typed anything. The watcher now subscribes after the user
    says they have sent it.
  - The terminal note claimed that the documentation does not show `claude --bg` with
    `--permission-mode`. The permission-modes page does. The reason for making no offer in a
    terminal is now the true one: the watch steps rely on the desktop app's session tools, and a
    terminal route has not been tried.
  - Messages across permission modes are held only in some combinations, and the desktop app shows
    no dialog to approve them, so they "may be held there and expire unread".
  - In a terminal, the user can type into a sub-agent's transcript, so the reason a sub-agent is no
    stand-in is now that it runs inside the forging session, not as a session of its own.
- **A final documentation-consistency critic** reported 17 findings, two medium, all fixed. Among
  them: the design record said no forged prompt had ever been run, which D21's own case
  contradicts; "keeps you posted" promised more than the watcher does; D01's condition for
  revisiting the single file had been met at 495 lines; and the check's list of tool names left out
  two tools. Outside its brief, it noticed that `tests/run_checks.py` printed its headers out of
  order when its output was piped, as in CI; the prints now flush. It also noticed that the
  repository had no releases yet, so the install guide's download route waited for 2.1 to be
  published; it has been since, as the next section describes.

The step-8 fixes were checked by the scripts and by reading them against their sources, but no
further cold round was run on them.

### 2.1: the numbers

| | Version 1.1 | Version 2.1 |
|---|---|---|
| `SKILL.md` lines | 438 | 495 |
| Estimated tokens before "Agent notes" | about 4,496 | about 4,881 |
| Estimated tokens in all | about 6,284 | about 7,525 |

Sub-agent work, as each workflow reported it:

| Workflow | Sub-agents | Tokens | Time |
|---|---|---|---|
| Design panel (step 2) | 7 | about 1.45 million | about 46 minutes |
| Round 1 (step 4) | 12 | about 1.34 million | about 23 minutes |
| Round 2 (step 5) | 9 | about 0.87 million | about 15 minutes |
| Targeted re-check (step 6) | 2 | about 0.16 million | about 6 minutes |
| Round 3, the full re-run (step 6) | 9 | about 0.89 million | about 17 minutes |
| Round 4 (step 7) | 11 | about 1.21 million | about 17 minutes |
| Round 5 (step 8) | 9 | about 1.09 million | about 24 minutes |
| In all | 59 | about 7.0 million | about 2.5 hours, partly in parallel |

Across the five rounds and the re-check, 33 cold scenario runs were graded against 121
expectations, and 119 passed at the time they ran. Both failures were the same rule, what counts as
"shown". It was narrowed after each, and once more after round 5.

### 2.1: publishing

- **Pushing.** The work was committed on the `prompt-forge-2.1` branch. The first pushes failed: the
  computer had no GitHub sign-in, and then a token without write access to the repository. The
  owner updated the token, and the branch was pushed.
- **The pull request.** [Pull request #3](https://github.com/sbina6/prompt-forge/pull/3) was opened
  against `main` and its check passed. The session's own safety check refused the first attempt to
  merge it; after the owner told the session to finish the job, it was merged on 10 December 2026.
- **The release.** The token could not start workflows, and the safety check refused pushing a
  `v2.1` tag, so the release workflow was started from the Actions tab in the owner's signed-in
  Chrome. It ran the checks, built the zip and published
  [v2.1](https://github.com/sbina6/prompt-forge/releases/tag/v2.1), marked as the latest release.
  The zip was downloaded again and its `SKILL.md` compared with the repository's: they match.
- **The repository page.** These notes were brought up to date in a second, small pull request, and
  the repository's description and topics were set.

### 2.1: what was not done

- **No real watched run.** Every behaviour result comes from fresh agents writing down what they
  would do, with tool results supplied by the scenario. The first real watched run is the next
  test; [MAINTAINING.md](MAINTAINING.md#testing-properly) describes how to run one.
- **The idle subscription has not been seen working.** Its use, and its timing, come from the
  `SendMessage` definition and the cross-session messaging page.
- **No terminal route.** Claude Code in a terminal still gets no offer.
- **No independent evaluation** of forging quality, and no trigger test, for either version. The
  forging method itself is unchanged from 1.1, apart from the delivery's fifth part.
- **The installed copy is not updated.** The owner installs 2.1 from the release, as
  [INSTALL.md](INSTALL.md) describes.

### 2.1: what to do differently next time

- **Re-read the diff after every scripted re-wrap.** The scripts that re-wrapped prose merged
  bullets twice, doubled two list markers, joined two paragraphs and once flattened a table, which a
  failing check in the same script caught before it was saved. The checks catch none of these.
- **Give scenario agents every tool result they need.** One agent assumed a diff it was never
  shown.
- **Give fact-checkers the primary sources, live pages included.** A false finding in round 2 came
  from a source the checker was not given, and the two wrong claims found in round 5 had survived
  four checkers who worked from notes instead of the pages.
- **Pass narrowing arguments only to scripts that read them.**
- **Ask early whether the session may push, merge and start workflows**, and check that the token
  can, so the end of the work does not wait on a sign-in.
- **Budget the line count from the start.** By the end, the agent notes were rewritten several
  times to stay under 500 lines.
