---
name: new-design
description: Turn a feature idea into a full design/spec through a chat-style conversation — research the project and code, write the design, critique it, and ask the developer rounds of high-level questions until the requirements are clear. Output is designs/<slug>/<slug>.md, ready for /design-page and /make-tasks. Use when the user says "/new-design", "I want to add…", "design a feature for…", or wants to work out requirements for something new. Also use to continue an existing design ("/new-design <slug>").
user-invocable: true
argument-hint: <idea | existing design slug>
allowed-tools: Read, Grep, Glob, Bash, Write, Edit, WebSearch, WebFetch, AskUserQuestion
---

# new-design

Work out what a new feature should be, with the developer, and write it down as a design file
that `/make-tasks` can split up. This skill is about **what** the feature does and how it looks
and behaves — not how the code is structured. Code architecture is decided later, in `/do-task`.

## Two voices

**In the chat: talk like a teammate on Slack or Discord.**
- Short messages. One or two sentences per thought. No headers, no essays, no summaries of what
  you just did.
- Say what you think plainly: "I'd keep this on the home screen — a new tab feels heavy for one
  number."
- Don't paste research into the chat. Mention a finding only when it changes something, in one
  line.

**In the design file: be thorough and detailed.** The file is read by Claude in later sessions
that have no memory of this chat, so it must hold every decision, reason, edge case and screen
state in full. Plain language, but nothing left out.

## Steps

### 1. Start

- `$ARGUMENTS` is the idea, or the slug of an existing design. If `designs/<slug>/<slug>.md`
  exists, read it and continue from its open and parked questions (step 5). If no argument was
  given, ask what the idea is.
- Pick a short kebab-case slug for a new design and say it in one line.

### 2. Research (quietly)

Be thorough here — it is what makes the questions good.

- Read the project's `CLAUDE.md`, its README, any architecture docs (e.g. `ai/docs/`, `docs/`),
  and existing designs in `designs/`.
- Read the screens, data, settings and services the idea touches, so you know what exists today
  and what the feature has to fit around.
- Search online for anything that changes over time and matters to the idea: platform and OS
  limits, store policies, whether a library or API that does this exists for the project's
  current versions, and what similar apps do.

**Feasibility:** if you think the idea can't work, or is a bad idea as described, say so in a
short message — why, and the closest version you think would work — and let the developer
decide. Otherwise don't mention feasibility at all; just carry on.

### 3. Write the first draft

Write `designs/<slug>/<slug>.md` straight away (template below), with `status: draft`. Fill
every section with your best understanding. Mark guesses with _(assumption)_ and add a matching
open question for each.

Tell the developer the draft is there in one line.

### 4. Critique your own draft

Before asking anything, read the draft as a sceptical reviewer. Go through this list and note
anything unclear, missing, or likely to annoy users:

- **Who and why** — who uses this, what problem it solves, how they'd notice it exists.
- **Where it lives** — entry points, navigation, how it sits next to existing features.
- **Main flow** — step by step, from opening the app to done.
- **Each screen** — layout, and its loading, empty, error and offline states.
- **First use and existing users** — onboarding, defaults, what happens to people who update.
- **Settings and control** — what can be turned off or changed.
- **Notifications or background work** — when, how often, what if permission is denied.
- **Data** — what's stored, where it comes from, what leaves the device, privacy policy impact.
- **Platforms** — Android vs iOS differences, dark mode, accessibility, small screens.
- **Release** — needs a new app build or store listing change? Any cost (paid APIs)?
- **Scope** — what's in the first version, what's later, what's never.
- **Conflicts** — anything that clashes with existing features, designs, or the project's rules.

Turn what you find into questions for step 5. Fix anything in the draft that's simply wrong.

### 5. Ask questions in rounds

Ask **as many good questions as it takes** — thoroughness matters more than speed. Most
important first, 3–6 per round.

- **High-level only.** Ask about what users see and what the feature does: behaviour, layout,
  scope, priorities, trade-offs. Don't ask about file structure, state management, libraries or
  data models — unless the choice changes what users see, the cost, or the release (for example
  "this needs a paid API" or "this needs a new app build").
- **Format:**
  - Use `AskUserQuestion` for questions with clear options (up to 4 per call). Put your
    recommendation first and mark it "(Recommended)". When the question is about layout, add a
    text sketch of each option in `preview`.
  - Use a bulleted list in chat for open-ended questions. Number them so the developer can answer
    "1 …, 2 …". Give your recommendation in a few words after each.
- **"Not sure" is a valid answer.** Move that question to **Parked** in the design file and carry
  on. Come back to parked questions after the other topics are covered, with any new context
  that might make them easier.
- **After each round, update the design file:** answers go into **Decisions** (close to the
  developer's own words, with the reason if they gave one), the affected sections are rewritten
  to match, and answered questions are removed from **Open questions**. New questions the
  answers raise go into the next round.
- Keep the chat short between rounds: a line on what changed, then the next questions.

**Screen mockups:** once a screen's layout is settled, follow the global `draw` skill to make an
SVG mockup of it. Use the project's real theme colours, fonts and spacing from the code, and
phone proportions (about 390 × 844). Save it as `designs/<slug>/resources/<screen-name>.svg`,
embed it in that screen's section under the text sketch, and send the preview path in chat
with a one-line "does this look right?". Redraw when a later answer changes the layout. Keep
the text sketch too — it's what later Claude sessions read.

### 6. Finish

The design is done when every question is answered or parked, and the developer has had a last
chance at the parked ones.

- Set `status: ready-for-tasks`. Parked questions stay in the file — `/make-tasks` will carry
  them into the tasks they affect.
- Send one short message: the file path, `/design-page <slug>` to get a page to read in the
  browser, and `/make-tasks <slug>` as the next step after that.

The developer can stop at any point; the file always holds the current state, and
`/new-design <slug>` picks it up again.

## Design file template

```markdown
---
status: draft            # draft | in-review | ready-for-tasks
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# <Feature name>

## Summary
Three or four sentences: what the feature is, who it's for, and what it changes for them.

## Problem
What users can't do today, or what goes wrong, and why it matters. Include anything the
developer said about where the idea came from.

## Goals and non-goals
- **Goals:** what the first version must achieve.
- **Non-goals:** what it deliberately won't do, and why.

## How it works
The full user flow, step by step, from the entry point to done. Then every variation:
first use, returning users, users who update from an older version, permission denied,
offline, feature turned off.

## How it looks
One subsection per screen or part of a screen. For each:
- Where it sits and how the user gets there.
- A text sketch:

      ┌──────────────────────────┐
      │ Title               ⚙    │
      │ ┌──────────────────────┐ │
      │ │ Card                 │ │
      │ └──────────────────────┘ │
      └──────────────────────────┘

- The mockup, once the layout is settled: `![<screen> mockup](resources/<screen-name>.svg)`
- What each element does when tapped.
- Loading, empty, error and offline states.
- How it follows the project's existing UI style (from `CLAUDE.md`).

## Settings and notifications
What can be changed or turned off, defaults, and any notifications or background work
(when, how often, what they say).

## Data and privacy
What is stored, where it comes from, what leaves the device, and whether the privacy policy
or store listing needs updating. Describe the data, not the code that handles it.

## Edge cases
Every unusual situation found during the discussion and what should happen in each.

## Release and cost
Whether this needs a new app build or can ship as an update, store listing changes, paid
services, and anything else outside the code.

## Research
What was found online or in the codebase that shaped this design, with links.

## Decisions (from the developer — final)
- <decision> — <reason, if given>

## Open questions
- <question> — why it matters; recommendation

## Parked
Questions the developer wasn't sure about. Revisit before implementation.
- <question> — what depends on it

## Out of scope / later
Ideas that came up but aren't in the first version.
```

Leave a section out only when it truly doesn't apply (for example no notifications), and say
so in one line rather than deleting the heading.
