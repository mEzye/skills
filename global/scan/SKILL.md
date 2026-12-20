---
name: scan
description: Build or update MAP.md, a map of the project for agents. It describes what is on each screen and where the code for it lives, with file paths and the names to search for in each file. Use when the user runs /scan or asks to map the project.
---

# Scan

The scan writes `MAP.md` in the project root. When the user says "the sidebar on the left", an agent with the map knows what is there and which file to open, without screenshots and without searching the whole project.

Load the `agents-orchestrate` skill first and run the scan through it. It decides how to split the work, which tiers to use and which agents to reuse. Every agent that maps a part of the project loads this skill too and follows [Mapping a part](#mapping-a-part).

## Steps

1. Read `MAP.md` if it exists. Update it instead of writing a new one.
2. Map the code: entry points, main folders and modules, and how they connect. In a large project, give each area to its own typist.
3. Map the screens, if the project has an interface. A workhorse runs the app, opens every screen and state, takes screenshots and records what is where: top, left, center, right, dialogs, menus. For each part it finds the code that renders it.
4. Merge the results, open a few links to check that they lead to the right place, and write `MAP.md`.
5. Tell the user what the map covers and what it does not.

`MAP.md` changes rarely and belongs in git. Do not add it to `.gitignore`.

## What goes in the map

- Screens first, in the order the user meets them. For each screen, its parts by position.
- Then the code that has no screen: API, database, background jobs, configuration.
- Each entry has a file path and, where the file is large, the name to search for: a component, function, class, route or CSS class.
- No line numbers. They change with every edit above them.
- Only what exists now. No plans and no history.
- One line per entry.

## Example

```markdown
# Map

## Main screen `/`

- Left: sidebar with navigation and the project list. `src/components/Sidebar.tsx`, `ProjectList`
- Top: header with search and the account menu. `src/components/Header.tsx`, `AccountMenu`
- Center: task board with one column per status. `src/pages/Board.tsx`, `BoardColumn`
- Dialog: new task form, opened by "Add task". `src/components/TaskDialog.tsx`

## Code without a screen

- API routes, one file per resource: `server/routes/`
- Database schema: `server/db/schema.ts`
- Sessions: `server/auth/session.ts`, `validateSession`
```

## Mapping a part

This section is for the agent that maps one part: an area of the code or a set of screens. You only read and look. Never change code, data or settings.

Code:

- Start from the entry points of your area, then follow the imports.
- Record what each main folder, module or file is for and how it connects to the rest.
- Skip generated files, dependencies and build output.

Screens:

- Run the app as the project describes, or use the running instance the brief names.
- Open every screen and state in your part: empty, loading, error, open menus and dialogs, narrow width if the app supports it.
- Take a screenshot of each, look at it, and record what is where and what opens from what.
- For each visible part, find the code that renders it. Search for the visible text or a nearby class name, then confirm it in the file.
- Iterate. Open the screen, look, record, then move to the next. Do not describe a screen you have not seen.

Entries follow [What goes in the map](#what-goes-in-the-map). Open each link once before you report it. When you cannot find the code for a visible part, say so in the entry instead of guessing.

Report your entries grouped by screen or area, then one line on what you did not cover and why.

## Keeping it current

A full scan runs only when the user starts `/scan`. At the start of other work the orchestrator fixes small mismatches in the map and suggests `/scan` when the map is missing or far out of date.
