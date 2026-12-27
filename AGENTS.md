# AGENTS.md

Instructions for any AI agent working on the AIE 2026 final assignment.

This file holds the essentials. **Read [CLAUDE.md](CLAUDE.md) before you start**: it has the full requirements, design and current status for every agent, not only Claude. If the two files differ, `CLAUDE.md` wins. Update project details and status there, not here.

## Goal

Create an open learner model that students can use to gauge their own competency and knowledge. It is built into Quri, a learning support app, and improves its multilingual learning experience: students take a quiz on each lecture in a language they choose, then see their progress, the answers behind it and what to study next.

The AI model, Amazon Nova Lite on AWS (free tier), will:

1. Generate the quizzes from the lecture content.
2. Check the quizzes.
3. Update the dashboard dedicated to the student's learning progress.

**To be decided by the project owner:** whether "check" means reviewing the generated questions, marking the student's answers, or both. Until then, tested code marks answers and calculates scores, as `CLAUDE.md` requires.

Deadline: March 1, 2027, 03:00 UTC.

## How to work

1. Understand the objective.
2. Ask at least three clarifying questions before a complex task, and ask whenever something is unclear.
3. Write a plan and **wait for approval before any multi-step task**. If there are several approaches, explain the tradeoffs.
4. Execute step by step, within the agreed scope.
5. Review the output and improve weak areas before you deliver it.

Keep outputs concise, use practical examples, and put quality before speed.

## Where things go

| Place | Content |
|---|---|
| [Cinnamon045/open-quri](https://github.com/Cinnamon045/open-quri) | All application code. This fork is the submission. Follow its own `AGENTS.md` and `CLAUDE.md` too, but write in English. |
| This repository | Planning and supporting files only. Do not build an app here. |
| `workflows/` | Workflow instructions, agent definitions, process documents |
| `outputs/` | Completed work and deliverables |
| `resources/` | Reference material, examples, research |
| `drafts/` | Work in progress and temporary files |
| `templates/` | Reusable templates |

## Never

- Commit secrets, `.env`, `index.sqlite`, course materials, recordings, the assignment brief, or quizzes generated from course materials. Both repositories are public.
- Invent requirements, course content, test results, trial feedback or the project owner's experience. Ask instead.
- Replace the existing open-quri technology stack.
- Let a language model calculate a learner's score, unless the project owner decides otherwise (see Goal).
- Push to `main` or merge a pull request unless the project owner asks.

## Before you say it is done

For code in the fork, run the tests and checks listed under "Commands" in `CLAUDE.md`, and add tests for new features. Report failures and anything you could not check.
