---
name: design-page
description: Turn a finished design file (designs/<slug>/<slug>.md, made by /new-design) into one short, self-contained HTML page for the developer — an overview, diagrams where they help, the screen mockups, and the open questions and deferrals. Leaves out the detail the design file holds for later Claude sessions. Saved next to the design as designs/<slug>/<slug>.html, which lands in the reader repo. Use when the user says "/design-page", "make a page for this design", or wants to look over a design after /new-design finishes.
user-invocable: true
argument-hint: <design slug | path to design file>
allowed-tools: Read, Grep, Glob, Bash, Write, Edit, mcp__claude-artifacts__guide
---

# design-page

Make a short page the developer can read in a browser to see a design at a glance. The design
file is written for later Claude sessions, so it is long: every edge case, state, decision and
reason. **That detail stays in the file.** The page gives the developer only:

- an **overview** of what the feature is and how it works,
- **diagrams** where a picture explains it faster than words,
- the **mockups**,
- the **open questions** and **deferrals**.

Aim for a page that reads in about two minutes. When unsure whether something belongs, leave it
out — the developer can open the design file for detail.

The page adds no new decisions. If you spot a gap or a contradiction while building it, add it
to "Open questions" marked "Found while making this page" and mention it in chat — don't fix
the design file from here.

## Where things are

- Design: `designs/<slug>/<slug>.md`, from the project root. In the developer's projects
  `designs/` is a symlink into the reader repo (`~/Developer/reader/Projects/Github/<project>/designs`),
  so the page written next to it is in the reader repo too. Check with `ls -la designs`.
- If there is no `designs/` symlink, or the argument is a path, use the folder the design file
  is in. If `designs/` is a plain folder (not in the reader repo), say so in one line and ask
  where in `~/Developer/reader/Projects/Github/` the page should go.
- Output: `designs/<slug>/<slug>.html`. Overwrite it on later runs — it is always rebuilt from
  the design file.

## Steps

1. **Read** the design file in full, and every mockup in `designs/<slug>/resources/` that it
   embeds. If `status` is still `draft`, say so in one line and build the page anyway, with a
   "Draft" badge at the top.
2. **Read the design rules:** call `mcp__claude-artifacts__guide` with `topic: "design"` and
   follow its Design section for how the page looks (see Style below). Read it fresh each run —
   it changes.
3. **Decide on diagrams** (see below). Draw any that help with the global `draw` skill and save
   them as `designs/<slug>/resources/diagram-<name>.svg`, so the next run can reuse them.
   Redraw one only if the design has changed what it shows.
4. **Build the page** (layout below). Inline every SVG straight into the HTML (paste the
   `<svg>` element, drop any `<?xml …?>` line) so the file works on its own when moved or
   opened from Obsidian. For raster images (`.png`, `.jpg`), embed as a base64 `data:` URL.
5. **Check it:** make sure the HTML is well formed, every mockup the design embeds is in the
   page, and nothing loads from outside except a Google Fonts stylesheet. Open it with
   `open designs/<slug>/<slug>.html` only if the developer asks.
6. **Report** in one line: the path, and how many open questions there are. Suggest
   `/make-tasks <slug>` as the next step if there are none.

Don't commit. The reader repo has its own commit rules; the developer commits when they're
happy.

## Diagrams

Draw one only when it explains something faster than the overview text does. Good fits:

- **User flow** with branches — screens and choices from the entry point to done.
- **States** — something that moves between states (off → scheduled → ringing → snoozed).
- **Data flow** — what moves between the phone, a server and other services, when the design
  sends anything off the device.
- **Where it lives** — how the new screens connect to existing navigation.

Skip a diagram when the flow is a straight line of three or four steps; a numbered list does
that. Most designs need zero to two diagrams. Keep labels in the design's own words, and use
the same colours and type as the page.

## Page layout

In this order:

1. **Header** — feature name, project name, status badge (`draft` / `in-review` /
   `ready-for-tasks`), and the updated date.
2. **Overview** — at most three short paragraphs: what the feature is and who it's for, the
   problem it solves, and how it works from the user's side. Then the main flow as a numbered
   list of at most about six steps, with any diagrams right after it. Write this fresh from
   the Summary, Problem and How it works sections — short and plain, not copied in full.
3. **Screens** — one card per screen: its name, one line on where it sits and how the user
   gets there, and the mockup at phone size (about 390 px wide). Put cards side by side on wide
   screens. If a screen has no mockup yet, show its text sketch in a `<pre>` block with a small
   "no mockup yet" label.
4. **Open questions** — every item from **Open questions** and **Parked**, each with one line
   on what depends on it and the recommendation, if the file gives one. Mark parked items
   "Parked". If there are none, show one line saying so.
5. **Deferrals** — what was pushed out of the first version: **Out of scope / later** and the
   **Non-goals**, one line each with the reason if the file gives one.

Leave out everything else: edge cases, every screen state, tap behaviour, settings, data and
privacy, release, research, and the decisions log. Exception: if one of those holds something
the developer must act on outside the code (a paid service, a privacy policy change, a store
listing change), add it as one line at the end of the Overview.

No table of contents — the page is short enough to scroll.

## Style

Follow the **Design** section of the artifact guide (step 2): the five-line comment at the top
of `<style>`, voice, colour, type, layout, the starter CSS, the light/dark/`data-theme`
handling, and its "leave out" list. This page is a **document** in the guide's terms:
conclusion first, one graphic that sums it up, then calm text under headings that state their
point.

Where this page differs from a published artifact:

- **Don't publish.** Ignore the guide's publishing steps and its "Pages" rules about claude.ai;
  the page is only a local file in the reader repo.
- **Self-contained.** Inline every image and SVG. The only outside request allowed is a Google
  Fonts stylesheet, with system font fallbacks so the page still reads offline. No JavaScript
  libraries.
- **Mockups keep the project's look.** They are drawn in the app's own theme; don't restyle
  them to match the page. Take the page's dominant colour from the project's theme where it
  fits, so page and mockups sit well together.
- **The guide's "PICTURE"** is the main-flow diagram if there is one, otherwise the mockups
  of the main screen.
- **Keep it short.** The guide's substance rule ("cover everything") does not override the
  page layout above — detail stays in the design file.
- Open questions stand out clearly, and the page prints cleanly (`@media print`: mockups and
  diagrams don't split across pages).
