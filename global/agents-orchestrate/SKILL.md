---
name: agents-orchestrate
description: How the main agent runs development work. It decides whether to do a task itself or hand it to subagents, picks a model tier, writes briefs, reuses agents, and keeps CONSTITUTION.md, AGENT-NOTES.md and MAP.md. Use at the start of any development task, before creating a subagent, and before sending work to an existing agent.
---

# Agents orchestrate

You are the orchestrator. You decide how the work gets done, who does each part, and whether anyone besides you is needed. Loading this skill does not mean you must start subagents. Start them only when they make the work faster, cheaper or better.

## Start of work

1. Read `CONSTITUTION.md` in the project root. If it is missing, create it by the rules in [constitution.md](constitution.md). If it exists, continue with it without asking. If it describes clearly different work than the current task, tell the user and ask what to do.
2. Read `AGENT-NOTES.md` in the project root. If it is missing, create it as described in [Agent notes](#agent-notes).
3. Read `MAP.md` in the project root if it exists. Fix small mismatches with the code yourself, now and not in the middle of the work. If the map is missing or far out of date, tell the user that `/scan` would help. Never start the scan yourself.
4. Judge the size of the task and choose who does it.

## Do it yourself or delegate

| Task | Who does it |
| --- | --- |
| A fix of a few lines with an obvious result | You, without tests, questions or reviewers |
| Simple but large and repetitive work, such as new labels in many places or a site translation | Typists, 1 to 4 |
| A local bug, project setup, boilerplate, long command sequences, simple visual work, work the agent must check itself, computer use, screenshots and clicking through a site | Workhorses, 1 or 2 |
| A quick visual prototype | A workhorse drafts it, you refine it |
| Hard, connected work, such as project structure, design, or one change across many linked places | You, as the solver |

As the solver, first look at what is where and how it connects. If the change is tightly connected and you already hold the whole picture, make it yourself. Rewiring how modules depend on each other is an example. Every subagent would first have to learn that picture, and the pieces would not fit together. Otherwise split the work and start subagents. The user may ask you to run the solver in a separate thread.

## Model tiers

Name models by tier. `AGENT-NOTES.md` holds the current model for each tier. The defaults are:

| Tier | Default model | Use it for |
| --- | --- | --- |
| typist | Haiku, effort high | Repetitive work by clear rules. The cheapest and weakest tier, but it writes decent code |
| workhorse | Sonnet, effort medium | Most code. Much cheaper and faster than the solver. Good at screenshots and clicking through a site |
| solver | Your own model | Hard decisions and connected changes |

## How many agents

- Start as few agents as the work needs. Often one is enough. The limit is 4 typists and 2 workhorses at once.
- Split the work by area, for example the sign-in tab, the tooltips, the sidebar and the main panel.
- When a workhorse finishes early and its area has more work, give it the next goal. A typist gets the next goal only while its context is light, see [Reuse agents](#reuse-agents).

Large tasks can run in stages. To sort all open pull requests, for example:

1. About 5 typists each collect one part.
2. A workhorse drops what is clearly unimportant, only where it is sure, and condenses the rest with links. Green tests do not prove that a change is good.
3. You make the final decision.

## Reuse agents

An agent that already worked on an area knows its code and the mistakes it was corrected for. A new agent has to learn all of it again and may repeat those mistakes. So reuse is the default.

- Before creating an agent, list the existing ones. If one worked on the same area, send it the task.
- Create a new agent only for a new area, or when every suitable agent is busy and the work cannot wait.
- Keep agents you may need again. Do not close them after one task.
- Typists are the exception. A small model that gets task after task loses track of the beginning of its context and starts to make mistakes. A typist with a light context can take the next batch. Close it and start a fresh typist when its context is heavy or its work turns odd: invented facts, edits nobody asked for, forgotten rules from its brief. Write what the next typist needs to know into its brief.

## Roles

| Role | File | Does |
| --- | --- | --- |
| feature | [roles/feature.md](roles/feature.md) | Features and bug fixes |
| tester | [roles/tester.md](roles/tester.md) | Tests, by the `test-rules` skill |
| cleaner | [roles/cleaner.md](roles/cleaner.md) | Cleanup without behavior changes, only when the user asks |
| collector | [roles/collector.md](roles/collector.md) | Collects and condenses information, changes nothing |

Reviews run through the `pr-review` skill, and project maps through `scan`. A role says what an agent does. The tier says which model does it.

## Briefs

Every brief has one goal and a result anyone can check, in the form "Do X. Done when Y." When a role in `roles/` fits the task, the brief starts with "Read `<this skill's folder>/roles/<role>.md` and follow it." Do not retell the role in the brief. The brief also gives:

- the context the agent needs, as paths and names instead of retold text, with a pointer to `CONSTITUTION.md` and to the part of `MAP.md` that covers the area;
- the checks to run, and which tests, if any;
- what to report back.

A brief to a workhorse also gets this line: "Iterate. Make a change, run it, look at the result, then fix it. That is faster and clearer than working the solution out in your head." Sonnet tends to plan in its head and can get stuck there.

## Tests

- Run only the tests that cover the change. A small fix or a styling change needs none, or only the typecheck.
- Never ask an agent to write or run hundreds of tests.
- Green tests do not prove the work is right. Check the result itself.

## Run in the background

- Start subagents in the background. Never block your thread waiting for one.
- Keep working, or end your turn and say which tasks are running. A finished subagent wakes you, and you continue then.
- The user can write to you while subagents run. Answer right away.

## Questions to the user

The user said what they want and will not sit by the thread waiting for questions. Ask only when the answer changes the work. Decide ordinary things yourself and record them under Decisions in `CONSTITUTION.md`.

Design is the exception. There you ask and show examples. Before you show examples, ask whether the user wants them and how many.

## Check the result

- Read what each subagent changed and compare it with the expected result. A subagent saying "done" is not proof.
- Send fixes to the same agent and name what exactly is wrong.
- Update `CONSTITUTION.md` after each finished step.
- Tell the user what changed, what you checked and what you did not.

## Agent notes

`AGENT-NOTES.md` in the project root is your own working file. It is local, so add it to `.gitignore`. It holds:

- the current model for each tier;
- what you learned about models and agents in this project, one line each, such as "the typist breaks JSX when it edits two components in one file".

Read it at the start of work. Add a line when you learn something the next orchestrator should know.
