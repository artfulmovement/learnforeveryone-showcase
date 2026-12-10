# Learn For Everyone

A learning web app with short lessons, quizzes, practice and mastery tracking, for kids and adults.

![Level C math: telling time on a clock card](assets/clock-card-1440.jpg)

Live at [learnforeveryone.com](https://learnforeveryone.com).
The source code is private. This repo shows what it does and how it works.

## The problem

Tutoring content is either unvetted or slow to write.
Kids get stuck when a question tests reading instead of the subject.
Review should target what a learner actually misses, not repeat the same questions.

## How it works

The engine does not know any subject. A course is a folder of chapters and question files.
Adding a course needs no code.
Models write lessons and question banks, then a validator checks schema, answers, concept tags and grade reading rules.
A second model plays an average student of that grade and fails any item it cannot read or solve.
A FastAPI service tracks mastery per concept and serves review questions that never repeat.
When a concept runs out of questions, new forms are generated and cached.
A React PWA is the front end, and releases move from staging to a pinned production checkout.

```mermaid
flowchart LR
  A["Course folders"] --> B["Model authoring"]
  B --> C["Validator"]
  C --> D["Student reviewer pass"]
  D --> E["FastAPI and SQLite"]
  E --> F["React PWA"]
  E --> G["Mastery and review"]
```

## Screens

Lesson screen, read mode, desktop:

![Lesson screen, desktop](assets/lesson-desktop-1280.jpg)

Practice question, desktop:

![Practice question, desktop](assets/practice-desktop-1280.jpg)

Lesson and practice at phone width:

<img src="assets/lesson-mobile-390.jpg" alt="Lesson screen, phone" width="300"> <img src="assets/practice-mobile-390.jpg" alt="Practice screen, phone" width="300">

## Stack

Python 3.12, FastAPI, SQLite, React 19, TypeScript, Vite, Tailwind, PWA, Vitest, pytest, Playwright, Claude for authoring and the in-app helper, launchd.

## Scale

Counted on 2026-12-10.

| | |
| --- | --- |
| Courses | 183: children's Explore and How Things Work courses, graded English, math and writing for grades 2 to 7, and for adults a free Quick course plus a paid Deep Dive on each topic across history, finance, science, technology, art and geography |
| Lessons | 1,796 chapters |
| Questions | about 31,500 quiz, exam and bank items |
| Tests | 1,352 pytest and 283 Vitest tests |
| Code | about 52,700 Python and 17,600 TypeScript lines |
| Commits | 552 since 2026-09-07 |

## What was hard

**Review questions that never repeat, at low latency.**
New question forms are generated and cached when a concept runs dry.
Making generation concurrent cut review wait time from 60 to 120 seconds down to about 18.

**Guarding content kids will read.**
Early-grade items follow a strict form the validator enforces: short stems, short options, plain computations.
The reviewer model hashes its own prompt, so any change to it forces every item to be reviewed again.

**Schema changes with live users.**
Every restart takes a database backup first, and one migration rebuilt the learners table with every row intact.
Production only moves on a promote command, and a failed release restores the previous build.

## Status

Live. Sample lessons, accounts, the home screen and the course map have shipped. Payments are next.
