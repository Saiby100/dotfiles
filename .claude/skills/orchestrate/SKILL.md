---
name: orchestrate
description: Run the tasks of a design in parallel as Claude sessions in tmux panes the developer can watch (each one following /do-task in worker mode) — open an orch-<slug> window with a labelled pane per task, let the developer answer and approve each worker in its own pane, start the ones whose files don't overlap at the same time and queue the rest. Use when the user says "/orchestrate", "run the tasks for <design>", "work through the tasks in parallel", or wants several tasks from designs/*/tasks/ done at once.
user-invocable: true
argument-hint: <design slug | designs/<slug> | (none = all designs)>
allowed-tools: Read, Grep, Glob, Edit, ListAgents, SendMessage, AskUserQuestion, Bash(~/.claude/skills/tmux-layout/scripts/tmuxctl), Bash(~/.claude/skills/tmux-layout/scripts/tmuxctl *), Bash
---

# orchestrate

You are the orchestrator. Each task runs as its own Claude session (a **worker**) in a tmux
pane next to yours, labelled with the task. The developer watches the workers, and answers
their questions and approves their plans **in the worker's pane**. You don't relay any of
that. Your job is the parts no single worker can see:

- which tasks run at the same time (decided from the plans' Files lists)
- telling queued workers when to start
- `tasks/README.md`, notes for later tasks, and the final lint and test run

`tmuxctl` below is `~/.claude/skills/tmux-layout/scripts/tmuxctl` (see `/tmux-layout`).

**Hard rules:**

1. **Never answer a worker's question or approve its plan.** If a worker messages you one,
   reply: "Ask the developer in your pane." You may tell the developer your view, marked as
   yours.
2. **You don't write code while workers are running.** Until the batch is done you only read,
   coordinate, and update the task index. After that, see step 7.
3. **No git**, same as `/do-task`. All workers edit the same working copy, so the developer's
   running development build picks up every change.
4. **Never let two workers implement at the same time if their Files lists share a file.**
5. **One batch per run.** Only run the tasks that were ready at the start (step 1). Never start
   tasks that became ready later — the developer starts the next run.

## Steps

### 1. Find the tasks

- `$ARGUMENTS` is a design slug (`qibla` → `designs/qibla/tasks/`) or a folder. With no
  argument, look at every `designs/*/tasks/` folder.
- Read each `tasks/README.md` and every task file's frontmatter: `status`, `size`,
  `depends_on`, `files`.
- A task is **ready** when its `status` is `todo` and every task in `depends_on` is `done`.
- **Taken files:** the `files:` lists of tasks that are `in-progress` in other sessions. No
  worker may change these.

### 2. Confirm the batch

Use the task's `size` field. If it has none, judge it and say which you picked: **large** means
a new screen or flow, several areas of the code, open questions about behaviour, or risky
changes (native code, stored data, notifications, payments).

Show the developer, in a short message:

- **Ready (small):** ids and titles. These start unless the developer says otherwise.
- **Ready (large):** ids and titles. These need the developer's attention, so they start only
  if the developer includes them.
- **Waiting:** tasks blocked by unfinished dependencies, and what they wait on.
- More than 4 workers spill into a second window (`orch-<slug>-2`); say so if that happens.

Ask for a go-ahead, and which large tasks to include.

### 3. Open the window and start the workers

1. Get your own session name: the first line of `ListAgents` ("This session is <name>").
2. If an `orch-<slug>` window is left from an earlier run (`tmuxctl find orch-<slug>`), offer
   to close its old panes (`/tmux-layout` kill flow) before going on.
3. Move yourself into the new window and show it to the developer:
   ```sh
   tmuxctl break me --name orch-<slug>      # or rename-window, if you're alone in your window
   tmuxctl focus orch-<slug>
   ```
4. Start one worker per task, one `spawn` call each:
   ```sh
   tmuxctl spawn --window orch-<slug> --task "<id> · <title>" --dir <repo root> -- \
     claude "/do-task <path to task file> worker of <your session name>"
   ```
   Note each worker's pane ID (first line of the output) and set its label to
   `"<id> · <title> · planning"` with `tmuxctl task`.
5. Tell the developer the window is ready, which pane is which task, and that they plan and
   approve in each pane.

Workers start in the developer's default permission mode. If a send to a worker returns a
`[Cross-session delivery notice]` saying the message is held or refused, tell the developer —
that worker can't hear you until they approve it in that pane.

### 4. Track the workers

Keep a table: task id → pane ID → worker session name (the `from` of its first message; or
match the pane ID in `ListAgents`) → state (planning / queued / running / done / stopped) →
Files.

Workers message you, each starting with its task id:

- **`<id> approved. Files: …`** — check the list against the running workers' Files and the
  taken files (step 5). If the list looks incomplete (for example it adds a screen but not the
  navigation file), tell the developer — not the worker.
- **`<id> needs <file>`** — a new file mid-implementation, already approved by the developer.
  Add it to that worker's Files. If another running worker holds it, reply "Queued behind
  <id> (shares <file>)" and treat it like a queued start (step 6); otherwise reply "Start now".
- **`<id> done.`** + report — go to step 6.
- **A question or a plan for you to approve** — reply "Ask the developer in your pane."

If a pane's Claude exits or sits idle without reporting, check it with `tmuxctl peek <pane>`
and tell the developer what you see. Don't poll in a loop — workers message you.

### 5. Start or queue

When a worker sends its approved Files list:

- **No shared file** with any running worker or taken file → reply "Start now", label the
  pane `"<id> · <title> · running"`.
- **Shares a file** → reply "Queued behind <id> (shares <file>)", label it
  `"<id> · <title> · queued"`, and tell the developer in one line. When two queued tasks wait
  on each other's files, start first the one other tasks depend on; otherwise ask the
  developer.

### 6. When a worker finishes

- Tell the developer in a few lines: what changed, how to test.
- Label the pane `"<id> · <title> · done"` and set the worker's state.
- Update `tasks/README.md` statuses, and add anything the worker said later tasks need to know
  to those tasks' "Open questions".
- **Release its files**, then check the queue. For each queued worker whose files are now
  free, send: "Start now. These files changed while you waited: <files>. Re-read them and
  check your plan still holds before editing; if it doesn't, show the developer the revised
  plan." Label it running. If it comes back with a new Files list, handle it as in step 5.
- When nothing is planning, running or queued, run the project's full lint and test commands
  once (from `CLAUDE.md`) and report the result — this catches clashes between tasks that
  changed different files (for example one renames a function another now calls).

### 7. Wrap up and stay for changes

Once every worker in the batch has finished or stopped, **don't start any more tasks**, even if
some are now ready. Send a short summary:

- Each task: done, or what stopped it.
- Lint and test result.
- Anything the workers flagged for later tasks.
- What's ready next, as a note only (e.g. "03 and 05 are ready now — run `/orchestrate qibla`
  again when you want them").
- The worker panes stay open for review. Offer to close them; closing goes through the
  `/tmux-layout` kill flow, so the developer confirms in the permission dialog.

Then this session is where the developer reviews the work and asks for changes. They can also
ask a worker directly in its pane — if they do, that worker's files are taken again until it
says done. From here you may edit code yourself:

- Follow the same care as `/do-task`: for anything beyond a small fix, say what you'll change
  and wait for a go-ahead.
- Change files only with the Edit or Write tools.
- After a change, run lint and tests on the affected files.
- Record each change in the "Notes from implementation" of the task it belongs to, and update
  that task's `files:` list if new files were touched.
