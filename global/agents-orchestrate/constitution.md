# Constitution rules

`CONSTITUTION.md` in the project root holds the state of the current work for every agent. It says what the work is, what is left, what is done and what the user decided. With it, a new subagent or a thread after context compaction continues the work without a long brief.

## Where it lives and who keeps it

- One file in the project root. It is local by default, so add it to `.gitignore`. Commit it only when the user asks.
- The orchestrator creates it when it is missing and keeps it current.
- Every agent reads it fully before it acts. When a brief, a summary or memory disagrees with it, the constitution wins.
- A brief points to the constitution instead of retelling it. A retelling drops rules.
- Never put secrets, tokens or private data in it.

The first line of the file says where these rules are: `Rules: agents-orchestrate skill, constitution.md.`

## Sections

- **Facts.** What the project and the task are, the paths and tools that matter.
- **To do.** Concrete items, each one checkable.
- **Done.** What is finished and how it was checked.
- **Do not touch.** Approved or frozen work. Changing it needs a yes from the user in the current session.
- **Decisions.** What the user decided, in the user's words where possible, with the date.
- **Open questions.** What only the user can answer.

## Keeping it short

A long file gets skimmed, and then it stops working. What goes in keeps it short, not a size limit.

- One line per entry. No logs and no story of what was tried.
- Give a path instead of copying text that lives elsewhere.
- A finished item moves from To do to Done. It does not stay in To do ticked.
- Never shorten, merge or delete entries in Done.
- A new decision on a topic replaces the old line on that topic.
- An answered question leaves Open questions, and its answer goes to Decisions.
- Update To do and Done after every finished step, not at the end.
- Record a user decision right away, so the next agent neither asks again nor undoes it.
