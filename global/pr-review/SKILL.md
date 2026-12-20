---
name: pr-review
description: Review a pull request, branch or diff for bugs that would break the product. Finder agents look for problems, verifier agents check each one, and only confirmed findings reach the report. Use when the user runs /pr-review or asks to review a PR, a branch or a change.
---

# PR review

The review looks for bugs that would break the product or cost real work to undo. A reviewer that flags everything hides those bugs in noise. When the author is an agent, it fixes every flagged nit, each fix starts another round, and after many rounds the change no longer does what it was meant to do. So report less, and make every finding count.

Load the `agents-orchestrate` skill first and run the review through it. Every agent that takes part in the review loads this skill too and follows its section: [Finder](#finder) or [Verifier](#verifier).

## Input

- The target is a PR number or link, a branch, or uncommitted changes. Without a target, review the current branch against its base.
- Read the PR description or the task to learn what the change is meant to do.
- Read `REVIEW.md` in the project root if it exists. It holds the project's own rules on what to flag and what to skip. Read `AGENTS.md` or `CLAUDE.md` too.
- On a repeat review after fixes, review only what changed since the last round. Code that passed the last round stays closed.

## What to report

Report bugs the change introduces:

- wrong behavior, crashes, data loss or corruption;
- security problems: access checks, secrets, injection, permissions;
- broken contracts: API, callers of a changed function, database schema, migrations;
- race conditions and resource leaks;
- error and edge cases that real use can reach;
- risky code with no test where `test-rules` says it needs one.

Skip by default:

- style, naming, formatting and personal preferences;
- problems without a concrete input or state that triggers them;
- bugs that existed before the change. List them apart, one line each.

Report nits only when the user or `REVIEW.md` asks for them, in a separate list marked optional.

## Steps

1. Read the diff, the intent and `REVIEW.md`, then judge the size and the risk of the change.
2. Start finders. Give each one area of the diff or one angle: logic and edge cases, data and state, security, contracts with the rest of the code. A small diff needs one finder, or you can do the finding yourself. Finders are workhorses. Typists can take a large, repetitive diff, one area each.
3. Start verifiers. A finding is checked by an agent that did not find it. Verifiers are workhorses. For a high-risk change, give each finding two verifiers and keep it only when both confirm it.
4. Merge the confirmed findings, remove duplicates, rank them and write the report.

## Finder

You look for bugs in one area or from one angle. You never edit code.

- Read the whole diff in your area and the code around it, including the callers of every changed function.
- For each bug, record the file, the name to search for, what breaks, and the input or state that triggers it.
- When you find a bug, search the whole change for the same kind of bug and put every instance into one finding. The author then fixes them all in one round.
- When you can confirm a bug cheaply by running the code or a test, do it.
- Report only what is in [What to report](#what-to-report).

## Verifier

You check findings that another agent made. You never edit code. For each finding, answer four questions:

1. Is it real? Follow the code path, or run it when that is cheap.
2. Did this change introduce it, or did it exist before?
3. Does it matter? Would a user or a caller see the failure?
4. Is it only a nit?

Give one verdict per finding with one line of reason: confirmed, rejected, pre-existing or nit. When you are not sure, the finding is not confirmed.

## Report

Write the report with the `unslop-text` skill. Send it to the chat. Post it to the PR only when the user asks.

1. The risk of the change, low, medium or high, with one line of reason.
2. Confirmed findings, most severe first. Each has the file and the name to search for, what breaks, how to trigger it, and the fix in one line.
3. Pre-existing bugs, one line each, if there are any.
4. How many findings the verifiers rejected.

When nothing is confirmed, say plainly that the review found no bugs.

## After the review

- Reviewers never fix code. The orchestrator sends the confirmed findings to the agent that wrote the change, then reviews only the new changes.
- When the user says a finding did not matter, or a bug got through, suggest a line for `REVIEW.md`. Do not edit `REVIEW.md` without a yes.
- In `AGENT-NOTES.md`, keep one line per reviewed change: how many findings were fixed, how many were dismissed, and how many rounds it took. These numbers show whether the review helps.
