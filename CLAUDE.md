# CLAUDE.md

This file gives Claude Code guidance for the AIE 2026 final assignment.

## Rules

- Always ask at least three clarifying questions before starting any complex task.
- Always present a plan before execution.
- Never make assumptions when important information is missing.
- Keep outputs concise and relevant.
- Do not add filler content to increase length.
- Stay within requested word counts and formats.
- Use practical examples whenever possible.
- When multiple approaches exist, explain the tradeoffs.
- If uncertain, ask before proceeding.
- Review outputs before final delivery.

## Core Workflow Rules

- **Always present a written plan and wait for approval before beginning any multi-step task.**

## General Guidelines

- Keep responses concise and focused on the task at hand.
- Use Markdown formatting for any structured output unless otherwise specified.
- Ask clarifying questions before proceeding if a request is ambiguous.
- Do not make assumptions about scope — confirm boundaries before acting.

## Folder Structure

These folders are in this repository, not in the open-quri fork.

- `/workflows`: Contains workflow instructions, agent definitions, and process documents.
- `/outputs`: Contains completed work and generated deliverables.
- `/resources`: Contains reference material, source documents, examples, and research.
- `/drafts`: Contains work in progress and temporary files.
- `/templates`: Contains reusable templates and frameworks.

## Agent Behavior

Before starting any task:

1. Understand the objective.
2. Ask clarifying questions if needed.
3. Create a plan.
4. Execute step by step.
5. Review the output.
6. Improve weak areas.
7. Deliver the final result.

Never skip planning for complex tasks.

Never prioritize speed over quality.

Always optimize for usefulness and accuracy.

## Project

Final assignment PJTg01: improve the multilingual learning experience of Quri, the course's learning support app, by developing on a fork of [open-quri](https://github.com/matsuolab/open-quri). Individual work.

- Submission opens January 25, 2027. **Deadline: March 1, 2027, 03:00 UTC.** Starting early is allowed.
- This file summarises brief version 1.0 (December 5, 2026). The brief may change and always wins over this file. Do not commit or reproduce the brief.

**This repository is not a fork of open-quri and is not the submission.** Do not build a separate app here. Application code goes in the fork, [Cinnamon045/open-quri](https://github.com/Cinnamon045/open-quri), where open-quri's own `CLAUDE.md` and `.claude/skills` also apply. Its rule to write in Japanese is relaxed for this assignment: English is preferred.

## Direction (theme confirmed by the project owner)

Theme 4, comprehension checks in the learner's language, extended with an open learner view: learners see what the checks say about their understanding of each topic, why, and what to study next, all in their display language.

The brief has four themes and requires at least one: 1) interface, 2) materials and recordings, 3) AI chat, 4) comprehension checks. It does not ask for an open learner system; that is our approach to Theme 4, so the multilingual benefit must stay at the centre.

What open-quri already has, to extend rather than rebuild:

- Quiz screens in `apps/learning-app/src/components/screen/quiz` and `src/features/quiz`: yes/no questions with explanations, scores per topic and past sessions.
- `src/features/recommendations`, and a contract that recommends from weak quiz topics.
- Quiz results carry the actual `locale` of the question text, which can differ from the display language.
- Mock quiz data in `src/mocks/handlers/quiz.ts`. Quiz endpoints in `apps/demo-api` are stubs.

Baseline of unmodified open-quri (commit 4ee8b6a, mock mode, December 27, 2026). This is mock data, not production content:

- Quiz questions available per language, out of 13: Japanese 12, English 12, Arabic 1, Spanish 0, French 0, Hindi 0. Only 2 questions have an explanation, in Japanese and English only.
- With Spanish set, the interface is Spanish but the questions are English or Japanese, with no visible language label.
- An explanation is shown only in the question's language. The Arabic question loses its explanation although an English one exists.
- A quiz always has 10 questions, and the correct answers appear only at the end. Results show a percentage per topic, even from 2 answers, and no next step.
- Tests pass for all JavaScript packages and for chat-core, primitives and chat-presentation-adapters. The demo-api tests could not run: they download a tokenizer file from a host that was blocked.

## What to build (requested by the project owner)

For each lecture (one per week), generate a quiz from that lecture's content. The learner picks the quiz language. Results are recorded in an open learner model, shown as a dashboard of learning progress.

1. **Quiz generation**, in `apps/demo-api`.
   - Source: the lecture's text blocks in `index.sqlite`, which carry page numbers.
   - Generate once per lecture, save the result, then translate it. Every language gets the same questions, so results are comparable and cost does not grow with each attempt.
   - Each question stores its topic, correct answer, explanation and source page. Reject any question without a valid source page.
   - The model then checks each question against its source page before learners see it. It does not mark answers: tested code does that and updates the dashboard after every quiz.
   - The learner can report a bad question or translation.
2. **Quiz language choice**, on the quiz start screen.
   - Separate from the display language, which is the default.
   - Languages: the six in the locale master (Japanese, English, Spanish, French, Arabic, Hindi) plus Chinese (`zh`, Simplified), Korean, Portuguese and German.
   - Add new ones to `locales.json` with `has_ui_dictionary: false`, so they work for quizzes without translating the whole interface. Check that this does not add them to the display language menu.
   - Label machine translation, with the original one action away. If a translation is missing, say so; never switch language silently.
3. **Learner model**: keep every answer with lecture, topic, quiz language, result and time. Results from all languages count towards the same topic, because the model measures the concept, not the language.
4. **Progress dashboard**: progress per lecture and per topic, change over time, the answers behind each result, and the next topic to review with a link to its page.
   - Show "not enough data" below a minimum number of answers.
   - The learner can rate their confidence and flag "wrong because of the translation"; flagged answers are shown separately.

Status (December 27, 2026), on the fork's branch `claude/sleepy-shannon-6kf3mu`:

- Part 1: built and tested with a stand-in model and made-up lectures. Not yet run with Amazon Nova Lite or the real `index.sqlite`, so question and translation quality are unknown.
  - `apps/demo-api/scripts/quizzes.py generate` makes 15 yes/no questions per lecture, with at most 3 topics, and saves them in `data/quiz.sqlite` (git-ignored). How to run it is in `apps/demo-api/README.md`.
  - Targets: every question has a valid page, and at least 27 of 30 sampled questions are correct. `quizzes.py sample --count 30` prints the sample for the project owner to check. The slides need a rationale for these targets.
  - Added library: `boto3` (Apache License 2.0), which connects to AWS Bedrock.
- Part 2: done in mock mode, with AI-written sample questions in ten languages that native speakers have not checked.
- Parts 3 and 4: done in mock mode and demo-api mode, at `/courses/<course>/progress`. The scoring rules are in `src/features/progress/learnerModel.ts`: the latest answer to each question counts, a result needs 3 questions, below 60% needs review and 80% or more is strong. These limits are our own choice and still need a rationale for the slides.
  - The next step opens the source page. In mock mode the page is only a placeholder, because the sample questions come from no real slide.
  - In mock mode, every lecture shares the same 13 sample questions, so an answer in one lecture can replace the same question from another.
  - `demo-api` offers only Japanese and English as display languages; quizzes work in all ten languages.

Mock mode shows the same flow with sample quizzes that we write ourselves, for screenshots and trials without a model.

Never commit `index.sqlite` or quizzes generated from the course materials. The brief does not say whether such quizzes may be published, so treat them as course materials unless the course staff say otherwise.

## Required (submission is rejected without these)

- M-1: Work on a fork of open-quri with a traceable commit history.
- M-2: Explain the problem from the project owner's real experience of using Quri, plus the design. Ask for this experience; never invent it.
- M-3: Works locally in mock mode or demo-api mode.
- M-4: Verify the effect and show results (see Verification).
- M-5: Existing tests and checks stay green; add tests for new features.
- M-6: No secrets, `.env`, course-material index (`index.sqlite`), course materials or recordings in the repository.
- M-7: "Final Assignment Work" section at the top of the root README: themes and work done, features, how to start and switch display language, main changes from open-quri, points to evaluate. Also list external libraries, APIs and data with their licences, and the reason for each added library.

Deliverables: the public fork's URL (Apache License 2.0) and slides as PDF. Acceptance is based on the slides, so they alone must show it works: theme and reason, design, implementation with screenshots in at least two display languages, targets with rationale and results, remaining issues and ideas. Also cover how to measure the effect in production, and how anything simulated in mock mode would really be produced.

Bonus: both modes work; real translation with quality, speed and cost; new UI text in all six languages; shared trial environment; cost estimate for 200,000 participants a year; demo video in the repository.

## Technical rules

- Do not replace the existing stack: React 19, TypeScript, Vite, TanStack Query, Zustand, Tailwind CSS, shadcn/ui and MSW; Python, FastAPI, uv, SQLite and pydantic-ai for the backend.
- Supported languages come from `packages/contracts/locales/locales.json` (Japanese, English, Spanish, French, Arabic, Hindi). Never hard-code a language list.
- UI text goes in `apps/learning-app/src/i18n/locales`. `ja.json` and `en.json` must have the same keys; aim to fill all six.
- Arabic is right-to-left. Check it with mixed Arabic, English terms and code.
- Never infer the content language from the display language; show the actual one.
- Scores are computed by tested, deterministic code, not by an LLM. With no answers, show "not enough data", never 0%.
- Use Amazon Nova Lite on AWS Bedrock to generate and check quizzes (chosen by the project owner). That environment is for running the system, not for coding tools.

## Verification

1. Set target levels before building, with a rationale from similar services, published studies or the usage scenario.
2. Measure before and after under the same conditions, starting with a baseline of unmodified open-quri.
3. Report real results, including misses with causes and next steps. Never invent results or trial feedback.

Write or generate evaluation questions ourselves. Trials with other people need their consent and must collect no personal information.

## Commands (in the open-quri fork)

Needs Node.js 24 and pnpm 10; uv for the Python packages.

```bash
pnpm install
pnpm dev:mock    # learning-app with mock data, no API key: http://localhost:5173
pnpm test
pnpm lint
pnpm format
```

In each changed Python package:

```bash
uv sync --all-extras
uv run pytest
uv run ruff check . && uv run ruff format --check .
```

## Course reference

AI Engineering 2026 Autumn: https://quri.omnicamp.us/courses/aie-2026 (sign-in required). Lectures are at 6:00 PM, on Mondays except Lecture 11. "..." marks a title cut off in the source screenshots.

| # | Date | Title |
|---|---|---|
| 1 | 10/19 | Introduction to AI Engineering and AI-Assisted Coding |
| 2 | 10/26 | Fundamentals of Foundation Models |
| 3 | 11/2 | AI Agents |
| 4 | 11/9 | Model Evaluation and Problem Formulation |
| 5 | 11/16 | Foundation Models and Data |
| 6 | 11/23 | External System Integration: Tools, MCP, and A2A / Introducti... |
| 7 | 11/30 | Cloud Infrastructure, Deployment, and Scaling |
| 8 | 12/7 | MLOps and Model Lifecycle Management |
| 9 | 12/14 | Continuous Improvement 1: Data and Prompt Engineering |
| 10 | 12/21 | Continuous Improvement 2: System Design, Latency, and Co... |
| 11 | 1/12 (Tue) | AI Adoption and Implementation in Practice |
| 12 | 1/18 | Security and Privacy |
| 13 | 1/25 | Additional Topics, Course Wrap-Up, and Final Assignment S... |

## Still needed from the project owner

- The `index.sqlite` file given to participants, kept out of git
- Access to Amazon Nova Lite on AWS Bedrock, and confirmation that a free tier covers it
- Their own experience of using Quri: display language and what was difficult
- The final assignment guidelines, which hold the detailed evaluation criteria and any rules on AI coding tools

Never invent requirements or course content. If something is missing, ask.
