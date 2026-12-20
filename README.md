# Skills

My skills for AI coding agents such as Claude Code and Codex. Each skill is a folder with a `SKILL.md` file that tells the agent how to do one kind of job.

## Working with subagents

Four skills work together. The main agent plans the work and hands parts of it to cheaper subagents.

| Skill | What it does |
| --- | --- |
| [agents-orchestrate](global/agents-orchestrate/) | Decides whether the main agent does a task itself or hands it to subagents. Picks the model, writes briefs and reuses agents that already know the code |
| [scan](global/scan/) | Runs on `/scan`. Builds `MAP.md`, which tells agents what is on each screen and which file renders it |
| [pr-review](global/pr-review/) | Runs on `/pr-review`. Finder agents look for bugs, other agents check each finding, and the report lists only confirmed bugs |
| [test-rules](global/test-rules/) | Decides which tests to write, run and delete |

`agents-orchestrate` sorts work into three model tiers:

| Tier | Default model | Gets |
| --- | --- | --- |
| typist | Haiku, effort high | Large, repetitive edits by clear rules |
| workhorse | Sonnet, effort medium | Most code, local bugs, setup, screenshots and clicking through a site |
| solver | The main agent's model | Structure, design, and changes across many linked places |

Subagents also get a role, which says what they do: `feature`, `tester`, `cleaner` or `collector`. The roles are in [agents-orchestrate/roles](global/agents-orchestrate/roles/).

The skills keep these files in the project root:

| File | Holds | In git |
| --- | --- | --- |
| `CONSTITUTION.md` | The current work: facts, to do, done, decisions. Every agent reads it first | No, unless you ask |
| `AGENT-NOTES.md` | The orchestrator's notes: the model for each tier and what it learned about them | No |
| `MAP.md` | The map of screens and code from `/scan` | Yes |
| `REVIEW.md` | Your rules for `pr-review`, written by you | Yes |

## Other skills

| Skill | What it does | Agent |
| --- | --- | --- |
| [chrome-devtools](project/chrome-devtools/) | Debugs and automates web pages through the Chrome DevTools MCP server | Any |
| [game-craft](global/game-craft/) | Art direction, HUD, controls and game feel for browser games | Any |
| [telegram-progress](global/telegram-progress/) | Sends agent progress to Telegram and brings your replies back | Codex |
| [unslop](global/unslop/) | Redesigns an interface that looks AI-generated | Codex |
| [unslop-text](global/unslop-text/) | Removes AI writing patterns from text | Any |
| [update-readme](global/update-readme/) | Writes a README for the people who use a project. The instructions are in Ukrainian | Any |
| [windows-control](global/windows-control/) | Controls Windows desktop apps through the Cua Driver MCP server | Claude Code |

## Install

Copy the whole skill folder, with its roles, references and scripts.

| Agent | All projects | One project |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.codex/skills/` | `.agents/skills/` |

Skills in `global/` work in any project. Skills in `project/` belong in a specific one. `scan` and `pr-review` load `agents-orchestrate`, so install the three together.

## Requirements

- `chrome-devtools` needs the `chrome-devtools-mcp` server.
- `windows-control` needs Cua Driver. See its [setup guide](global/windows-control/references/setup.md).
- `telegram-progress` needs a Telegram notifier MCP server with a reply router. Its `SKILL.md` contains paths from my computer, so change them before you use it.
- The optional scripts in `unslop` need Node.js and Playwright. Video export also needs ffmpeg.

## Credits

`unslop` is a Codex adaptation of [heydamir/unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky, licensed under [CC BY 4.0](global/unslop/LICENSE). Keep the credit in any copy.
