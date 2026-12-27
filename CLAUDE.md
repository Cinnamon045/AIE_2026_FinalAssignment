# CLAUDE.md

This file gives Claude Code guidance for the AIE 2026 final assignment.

## Project

Final assignment PJTg01: improve the multilingual learning experience of Quri, the course's learning support app, by developing on a fork of [open-quri](https://github.com/matsuolab/open-quri). Individual work.

- Submission opens January 25, 2027. **Deadline: March 1, 2027, 03:00 UTC.** Starting early is allowed.
- This file summarises brief version 1.0 (December 5, 2026). The brief may change and always wins over this file. Do not commit or reproduce the brief.

**This repository is not a fork of open-quri, so it cannot be the submission as it stands.** Do not build a separate app here. Application code goes in the fork, where open-quri's own `CLAUDE.md` and `.claude/skills` also apply. Its rule to write in Japanese is relaxed for this assignment: English is preferred.

## Direction (theme confirmed by the project owner)

Theme 4, comprehension checks in the learner's language, extended with an open learner view: learners see what the checks say about their understanding of each topic, why, and what to study next, all in their display language.

The brief has four themes and requires at least one: 1) interface, 2) materials and recordings, 3) AI chat, 4) comprehension checks. It does not ask for an open learner system; that is our approach to Theme 4, so the multilingual benefit must stay at the centre.

What open-quri already has, to extend rather than rebuild:

- Quiz screens in `apps/learning-app/src/components/screen/quiz` and `src/features/quiz`: yes/no questions with explanations, scores per topic and past sessions.
- `src/features/recommendations`, and a contract that recommends from weak quiz topics.
- Quiz results carry the actual `locale` of the question text, which can differ from the display language.
- Mock quiz data in `src/mocks/handlers/quiz.ts`. Quiz endpoints in `apps/demo-api` are stubs, so build in mock mode first.

Baseline of unmodified open-quri (commit 4ee8b6a, mock mode, December 27, 2026). This is mock data, not production content:

- Quiz questions available per language, out of 13: Japanese 12, English 12, Arabic 1, Spanish 0, French 0, Hindi 0. Only 2 questions have an explanation, in Japanese and English only.
- With Spanish set, the interface is Spanish but the questions are English or Japanese, with no visible language label.
- An explanation is shown only in the question's language. The Arabic question loses its explanation although an English one exists.
- A quiz always has 10 questions, and the correct answers appear only at the end. Results show a percentage per topic, even from 2 answers, and no next step.
- Tests pass for all JavaScript packages and for chat-core, primitives and chat-presentation-adapters. The demo-api tests could not run: they download a tokenizer file from a host that was blocked.

Features, in order:

1. Short checks in the learner's language, with explanations in that language.
2. Clear labels for the language of each question and for machine translation, with the original one action away.
3. Topic view: result per topic, how much evidence supports it, and the answers behind it.
4. Learner input: rate their own confidence and flag an answer that was wrong because of the translation, not the concept.
5. Next step: the topic to review, with the reason and a link to the material.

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
- For real models, prefer Amazon Nova Micro/Lite on the course's AWS Bedrock. That environment is for running the system, not for coding tools.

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

- The fork of open-quri
- Their own experience of using Quri: display language and what was difficult
- The final assignment guidelines, which hold the detailed evaluation criteria and any rules on AI coding tools

Never invent requirements or course content. If something is missing, ask.
