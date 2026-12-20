# Skills

My skills for AI coding agents such as Claude Code and Codex, for all kinds of tasks. Each skill is a folder with a `SKILL.md` file that tells the agent how to do one job.

## List

| Skill | What it does | Agent |
| --- | --- | --- |
| [agents-orchestrate](global/agents-orchestrate/) | Decides whether to do a task alone or with subagents, picks the model tier and keeps the project's working files | Any |
| [chrome-devtools](project/chrome-devtools/) | Debugs and automates web pages through the Chrome DevTools MCP server | Any |
| [game-craft](global/game-craft/) | Guides art direction, HUD, controls and game feel in browser games | Any |
| [pr-review](global/pr-review/) | Reviews a pull request or branch with finder and verifier agents and reports only confirmed bugs | Any |
| [scan](global/scan/) | Builds `MAP.md`, a map of a project's screens and code for agents | Any |
| [telegram-progress](global/telegram-progress/) | Sends agent progress to Telegram and brings your replies back | Codex |
| [test-rules](global/test-rules/) | Helps decide which tests to write, run and delete | Any |
| [unslop](global/unslop/) | Redesigns an interface that looks AI-generated | Codex |
| [unslop-text](global/unslop-text/) | Removes AI writing patterns from text | Any |
| [update-readme](global/update-readme/) | Writes a README for the people who use a project. Instructions are in Ukrainian | Any |
| [windows-control](global/windows-control/) | Controls Windows desktop apps through the Cua Driver MCP server | Claude Code |

## Install

Copy the whole skill folder, including its references and scripts.

| Agent | All projects | One project |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.codex/skills/` | `.agents/skills/` |

Skills in `global/` are useful in any project. Skills in `project/` belong in a specific one.

## Requirements

- `chrome-devtools` needs the `chrome-devtools-mcp` server.
- `windows-control` needs Cua Driver. See its [setup guide](global/windows-control/references/setup.md).
- `telegram-progress` needs a Telegram notifier MCP server with a reply router. Its `SKILL.md` contains paths from my computer, so change them before you use it.
- The optional scripts in `unslop` need Node.js and Playwright. Video export also needs ffmpeg.

## Credits

`unslop` is a Codex adaptation of [heydamir/unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky, licensed under [CC BY 4.0](global/unslop/LICENSE). Keep the credit in any copy.
