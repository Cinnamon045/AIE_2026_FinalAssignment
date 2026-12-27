# CLAUDE.md

This file gives Claude Code guidance for working in this repository.

## Project

Build an open learner system for the AIE 2026 course: https://quri.omnicamp.us/courses/aie-2026

An open learner system keeps a model of what each learner knows and shows that model to the learner, so they can inspect it, question it and use it to decide what to study next.

Status: no application code, dependencies or tests exist yet.

## Course requirements

NOT YET CONFIRMED. The course is hosted on Quri, which describes itself as an "AI adaptive learning platform". The course page requires sign-in, so its content must be supplied by the project owner. Before building, fill in:

- Modules, lessons and learning objectives
- Required features and deliverables
- Required or forbidden tools
- Grading criteria, deadline and submission method

Never invent course content or requirements. If something is missing, ask. The assignment brief wins over anything below.

## Core features

Build in this order, and keep each step working before starting the next:

1. **Course map**: modules, the skills each one teaches, and prerequisites between skills. Store it as data, not in UI code.
2. **Evidence**: record each quiz answer or exercise result with learner, skill, result and time. Keep the history; do not overwrite it.
3. **Learner model**: estimate mastery per skill from the evidence. Start with a simple rule that can be explained in one sentence.
4. **Open view**: show the learner their mastery per skill, how confident the estimate is, and the evidence behind it.
5. **Learner input**: let learners rate themselves or challenge an estimate. Store this separately from test evidence and show both.
6. **Next steps**: recommend what to study next, with the reason shown.

## Rules

- Every mastery estimate must be traceable to its evidence. With no evidence, show "not enough data", never 0%.
- Mastery is computed by tested, deterministic code. An LLM may write explanations or questions, but must not set scores.
- Label AI-generated content, and ground it in course material.
- Learners see only their own data. Collect the minimum, and let them export and delete it.
- Do not rely on colour alone to show mastery. Support keyboard use and small screens.
- Do not copy or scrape content behind the course login without permission.
- Keep API keys in environment variables; never commit them or real learner data. Use made-up learners for demos and tests.

## Definition of done

- Tests cover the mastery calculation, including no evidence, conflicting evidence and repeated attempts.
- The main flow works end to end: answer a question, see mastery change, see why, get a next step.
- README explains how to run the project and how mastery is calculated.

## Commands

None yet. Add install, run, test and lint commands here once the stack is chosen.

## Structure

None yet. Keep course data, learner model logic and UI in separate folders, and list them here.
