---
name: make-tasks
description: Break a design/spec file into small, self-contained task files that separate Claude sessions can each plan and implement on their own (with /do-task). Use when invoked on a spec, design doc, or review file, or when the user asks to "split this spec into tasks", "make tasks from this", or "break this down".
user-invocable: true
argument-hint: <spec name | designs/<spec> | path/to/spec.md>
allowed-tools: Read, Grep, Glob, Bash, Write
---

# make-tasks

Turn one spec file into a folder of task files. Each task file must give a fresh Claude session
— one that has never seen the spec or this conversation — enough context to plan and implement
the change with the developer.

**This skill only writes task files.** It never changes code, creates branches, commits, opens
issues, or decides how sessions are run. Its whole job is to take the information in the spec
apart and put it back together as tasks.

## Steps

1. **Find the spec and read it in full.** Specs usually live at `designs/<spec>/<spec>.md`.
   `$ARGUMENTS` can be:
   - **a spec name** (`qibla`) → `designs/qibla/qibla.md`
   - **a folder** (`designs/qibla`) → `<folder>/<folder name>.md`
   - **a file path** → use it as given

   If the expected file doesn't exist, use the only `.md` file in that folder. If there are
   several, or no folder matches, list what's in `designs/` and ask. If no argument was given,
   list the folders in `designs/` and ask which one.
2. **Check the design's status.** Designs made by `/new-design` have `status:` in their
   frontmatter.
   - `ready-for-tasks` → carry on.
   - `draft` or `in-review` → stop. Say the design isn't finished, list its open questions,
     and suggest `/new-design <slug>` to finish it. Only carry on if the developer says to
     anyway.
   - No `status` field (a spec not made by `/new-design`) → carry on, using any status tags
     inside the spec (see the split rules).
3. **Read the project's `CLAUDE.md`** and any docs the spec links to, so you know the
   project's rules (commit style, structure, patterns).
4. **Read the code the spec mentions.** Check that every file and line it refers to exists.
   Note the current commit (`git rev-parse --short HEAD`) — line numbers are only true at that
   commit. Don't review or redesign the spec here; just note anything that no longer matches the
   code so it can go in the task's "Open questions".
5. **Work out the split** (rules below).
6. **Show the split before writing anything.** A table:

   | id | title | size | depends_on | spec section |
   |----|-------|------|------------|--------------|

   Below it, list anything you skipped (deferred, rejected, already done) and why, and any
   shared change you gave to one task. Wait for the developer to approve or change it.
7. **Write the files** (layout below) once approved.
8. **Report** the folder path and the rounds from the index. Nothing else.

## Rules for the split

- **One task = one commit = one session.** A task should be small enough to plan, implement and
  test in one sitting. If the spec item is bigger, split it; if several spec items are trivial
  and touch the same place, they may be one task — say so in the split table.
- **Copy decisions word for word.** Any decision, constraint, or fact the spec records (often
  under headings like "Decisions", "Context", or "from user") goes into the task unchanged.
  Never summarise it — summarising is how a decision gets lost.
- **Keep open choices open.** If the spec says an option is "not yet chosen", or offers
  alternatives, put it under "Open questions". Do not pick one.
- **Carry parked questions over.** A design's "Parked" section holds questions the developer
  wasn't sure about. Copy each one into the "Open questions" of every task it affects, marked
  _(parked in the design)_, so `/do-task` asks it before planning. If a parked question
  affects the whole feature, mention it when showing the split.
- **Respect the spec's status tags.** Skip anything marked deferred, dropped, or rejected. If
  the spec has items not yet agreed, ask whether to include them.
- **Give every shared change to exactly one task.** If two items need the same change (for
  example both delete the same file), one task owns it and the other lists it under
  "Not this task".
- **Dependencies:** task B depends on task A if B builds on code A changes, or if B's approach
  only makes sense after A is done. Copy any ordering the spec states.
- **Don't decide what runs in parallel.** Which tasks can safely run at the same time depends
  on the exact files each one changes, and that is only known once `/do-task` has planned it.
  `/orchestrate` works it out from the plans. Only record `depends_on`.
- **Size:** mark each task `small` or `large`. `/orchestrate` runs small tasks in parallel
  with subagents and sends large ones to their own session.
  - **Small:** a clear change in a few files, no open questions that need real discussion, no
    new screens or layout decisions, low risk.
  - **Large:** a new screen or flow, several areas of the code, open questions about
    behaviour, or risky changes (native code, stored data, notifications, payments). When
    unsure, mark it large.
- **External changes** (database, third-party dashboards, store listings) go in the task that
  needs them, under "Open questions", as something the developer must run or approve.

## Output

Write to a `tasks/` folder next to the spec file, so the spec and its tasks stay together
(`designs/<spec>/tasks/`). If the folder already exists, ask before overwriting.

```
designs/<spec>/tasks/
  README.md
  01-<short-slug>.md
  02-<short-slug>.md
  ...
```

### README.md (the index)

```markdown
# Tasks: <spec title>

Made from `<spec path>` at commit `<sha>` on <YYYY-MM-DD>. Work on a task with `/do-task <slug> <id>`, or run the small ones with `/orchestrate <slug>`.

## Rounds

Order by dependencies only: a round can start once the rounds before it are done. Whether tasks
in the same round can run at the same time is decided after planning, by `/orchestrate`.

- **Round 1:** 01, 04, 06
- **Round 2:** 02, 05
- **Round 3:** 03

## Tasks

| id | title | size | status | depends_on |
|----|-------|------|--------|------------|
| 01 | [<title>](01-<slug>.md) | small | todo | – |

## Skipped from the spec

- <item> — <reason: deferred / dropped / not agreed>
```

### Task file

```markdown
---
id: "02"
title: <one line, says what changes>
status: todo            # todo | in-progress | done
size: small             # small (can run as a parallel subagent) | large (own session)
depends_on: ["01"]
files: []               # filled in by /do-task when its plan is approved
spec: <spec path>#<section heading>
base_commit: <sha>      # line numbers below are only true at this commit
---

# <title>

## Goal
One or two sentences: what is wrong or missing, and what "fixed" looks like.

## Decisions (from the spec — final)
Copied word for word from the spec. Don't change these without asking the developer.

## Background
What the spec says about the problem: cause, repro steps, examples. Enough that the reader
doesn't need to open the spec.

## Code
- `path/to/file.ts:33-44` — what is there and why it matters
- Links to any project docs that explain this area

## Open questions
Choices the spec left open, things that no longer match the code, and external changes the
developer must run or approve. Write "None" if there are none.

## Done when
Checks a person can carry out on the running app or in tests, for example "repro steps above
no longer crash".

## Not this task
What nearby work belongs to other tasks (with their ids), so the implementer doesn't do it twice.

## Notes from implementation
_Filled in by /do-task: answers given, decisions made, anything later tasks should know._
```

Write each task file so it stands alone: no "see above", no "as discussed", no references to
this conversation.
