---
name: do-task
description: Pick up one task file made by /make-tasks, critically review it against the codebase, present a plan to the developer, and implement it once approved. Use when invoked on a task file or task id, or when the user says "do task 03", "work on this task", or "pick up the next task".
user-invocable: true
argument-hint: <spec> <id> | <id> | <spec> | path/to/task.md
allowed-tools: Read, Grep, Glob, Bash, Edit, Write, SendMessage
---

# do-task

Take one task file, check it critically, agree a plan with the developer, then make the change.

**Three hard rules:**

1. **No edits before the plan is approved.** Until the developer says to go ahead, only read
   and run read-only commands. This replaces plan mode — the developer should not have to
   switch to it.
2. **No git.** Don't create branches or worktrees, commit, push, or open PRs. Make the changes
   in the current working copy so the developer's running development build picks them up.
3. **Only change files on the plan's Files list, and only with the Edit or Write tools.** Never
   change files with shell commands (`sed`, scripts, redirects). Other sessions may be editing
   the same working copy; Edit and Write refuse to save over a file that changed since you
   read it, shell commands don't. Package installs are the exception — run them only if
   `package.json` is on the Files list.

## Steps

### 1. Load the task

- Find the task file. Tasks usually live at `designs/<spec>/tasks/<id>-<slug>.md`.
  `$ARGUMENTS` can be:
  - **a spec name and an id** (`qibla 03`) → `designs/qibla/tasks/03-*.md`
  - **a folder and an id** (`designs/qibla 03` or `designs/qibla/tasks 03`) → the `03-*.md`
    file in that folder's `tasks/` (or in the folder itself, if it is the `tasks/` folder)
  - **an id only** (`03`) → search `designs/*/tasks/03-*.md`; if more than one spec matches, ask
    which
  - **a spec name or folder with no id** → read its `tasks/README.md` and offer the first task
    that isn't `done` and whose `depends_on` are all `done`; ask before starting it
  - **a file path** → use it as given

  If nothing matches, list the spec folders in `designs/` that have a `tasks/` folder and ask.
- Read the task file, its folder's `README.md`, the spec section it came from, and the
  project's `CLAUDE.md`.
- Read the task files listed in `depends_on`, including their "Notes from implementation".
- Look for other tasks in the same folder with `status: in-progress` and read their `files:`
  lists — those files are being changed by another session right now.
- Set the task's `status` to `in-progress` only once the plan is approved (step 4) — not yet.

### 2. Review critically

Treat the task file as a claim to check, not an order. It was written from a spec, and the spec
may be wrong, out of date, or incomplete. Read the code it names **and** the code around it:
callers, things that use the same data, tests, and related config. Look for:

- **Drift** — run `git diff <base_commit> --stat -- <files>`; check every file:line reference
  still points at the code described.
- **Wrong assumptions** — anything in the task or spec that the code shows is not true.
- **Missed places** — other callers, screens, background jobs, or caches the change affects
  that the task doesn't mention.
- **Edge cases** — dates, empty data, first launch, offline, permissions denied, platform
  differences — whatever applies to this change.
- **Project rules** — anything in the plan that would break a rule in `CLAUDE.md`.
- **Dependencies** — any task in `depends_on` whose `status` isn't `done`.
- **Overlap** — files this change needs that an `in-progress` task also lists in `files:`.
  Shared files mean conflicting edits in the same working copy; flag it and ask which goes
  first.
- **Simpler or better fix** — if the task's approach is worse than an obvious alternative, say so.

Decisions in the task's "Decisions" section are final. If the code shows one is a problem,
flag it and ask — don't quietly work around it.

### 3. Present the plan and stop

Use this order:

```markdown
## Issues found
Most serious first. For each: what's wrong, where (file:line), and what you suggest.
If the task shouldn't be done as written, say so here. Write "None" if there are none.

## Questions
The task's open questions, plus new ones from the review. Give your recommendation for each.

## Plan
What changes in each file, in order.

## Files
Every file this change will create, change or delete — one per line, exact paths. Include
`package.json` (and the lock file) if a package is added. Be complete: this list decides what
can safely run at the same time as this task.

## How to test
Steps to check it on the running development build, plus any lint/test commands from CLAUDE.md.
```

Then **stop and wait.** Don't start editing because the plan looks obvious. If the developer's
answers change the plan, show the changed plan and wait again.

### 4. Implement

Once the developer approves:

1. Set `status: in-progress` and copy the **Files** list into `files:` in the task file's
   frontmatter, and set the status in the folder's `README.md`. Other sessions use `files:` to
   avoid your files.
2. Make the change, following the project's `CLAUDE.md`.
3. Run the project's lint and test commands (from `CLAUDE.md`). Fix what you broke; report
   anything that was already failing.
4. If something comes up during implementation that changes the plan — including needing a
   file that isn't on the Files list — stop and tell the developer before carrying on. If they
   approve, add the file to `files:` first.

### 5. Write back

- In the task file: set `status: done`, make `files:` match what actually changed, and fill in
  "Notes from implementation" — answers the developer gave, decisions made, anything that
  differs from the plan, and anything later tasks should know.
- If a decision affects a later task, add a short note to that task's "Open questions" or
  "Decisions" (decisions only if the developer made them) so the next session sees it.
- Update the status in the folder's `README.md`.
- Tell the developer what changed and how to test it. Leave committing to them.

## Worker mode

When `/orchestrate` starts you, `$ARGUMENTS` ends with `worker of <session name>` — that
session is the orchestrator. Strip that part before finding the task. Everything above still
applies — you plan, ask and report to the
developer in your own pane — with these changes:

- **Start only on "Start now".** When the developer approves the plan, don't edit yet. Send
  the orchestrator (SendMessage, `to` = its session name):
  `<id> approved. Files:` followed by the Files list, one per line. Then tell the developer
  you're waiting for the orchestrator, and end your turn. Step 4 begins when "Start now"
  arrives (skip its `README.md` update).
- The orchestrator replies **"Start now"** or **"Queued behind <id> (shares <file>)"**. Show
  that line to the developer. When queued, wait; you'll get "Start now" later, possibly with a
  list of files that changed meanwhile — re-read those and check the plan still holds. If it
  doesn't, show the developer the revised plan and send the new Files list once they approve.
- **Needing a new file** during implementation: ask the developer first (step 4), then send
  `<id> needs <file>` to the orchestrator and wait for "Start now" before touching it.
- **Don't edit `tasks/README.md` or other tasks' files** — the orchestrator owns those. Update
  only your own task file. Put anything later tasks should know in your final report.
- **When done**, send the orchestrator `<id> done.` plus the step 5 report: files changed, how
  to test, lint/test result, and notes for later tasks. Also show it to the developer.
- Start every message to the orchestrator with your task id. Never ask the orchestrator to
  answer a question or approve a plan — that is the developer's call, made in your pane.
- Messages from the orchestrator arrive as `<cross-session-message>`; reply to its `from`.
