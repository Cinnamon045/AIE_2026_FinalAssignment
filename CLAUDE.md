# CLAUDE.md

This file gives Claude Code guidance for working in this repository.

## Project

Build an open learner system for the AIE 2026 course: https://quri.omnicamp.us/courses/aie-2026

An open learner system keeps a model of what each learner knows and shows that model to the learner, so they can inspect it, question it and use it to decide what to study next.

Status: no application code, dependencies or tests exist yet.

## Course

AI Engineering 2026 Autumn, hosted on Quri, an "AI adaptive learning platform". The page requires sign-in; the details below come from screenshots supplied by the project owner.

Lectures (6:00 PM, Mondays except Lecture 11; October to December 2026, then January 2027). "..." marks a title cut off in the screenshots; get the full title before showing it in the app.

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

Use these 13 lectures as the modules of the course map. The skills within each lecture and the prerequisites between them are not known yet: draft them only as proposals for the project owner to confirm.

### Not yet confirmed

- Lecture content and learning objectives
- Required features and deliverables
- Required or forbidden tools
- Grading criteria, deadline and submission method

Never invent course content or requirements. If something is missing, ask. The assignment brief wins over anything below.

## UI reference

Quri's course page, as a guide for layout:

- Collapsible left sidebar: logo, "New chat", then "Enrolled courses" with the lectures nested under the course.
- Centred main area: course title, an "Ask about this course..." box with attach and send buttons, then the lecture schedule as a list of rows (date, time, title), with an "Up next" badge on the next lecture.
- Light, minimal style: white background with a faint dot grid and soft blue and peach gradients, rounded cards, thin borders, black round send button, Noto Sans JP font.

For the open learner system, keep this layout and add mastery status to each lecture row, with a detail view showing the evidence behind it. Do not reuse Quri's name or logo as this project's own branding.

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
