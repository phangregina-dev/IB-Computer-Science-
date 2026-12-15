# IB Computer Science 2027

[![Live site](https://img.shields.io/badge/live%20site-online-0B6E8F)](https://phangregina-dev.github.io/ib-computer-science-2027/)
[![Deploy to GitHub Pages](https://github.com/phangregina-dev/ib-computer-science-2027/actions/workflows/static.yml/badge.svg)](https://github.com/phangregina-dev/ib-computer-science-2027/actions/workflows/static.yml)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey)](LICENSE)

A free study site for the **new IB Diploma Computer Science course** (first assessment May 2027), covering SL and HL. Every code example is shown in both **Java and Python**, the two languages the IB sets Paper 2 in.

**Live site:** https://ibcs.hueofhope.com (also at https://phangregina-dev.github.io/ib-computer-science-2027/)

**What's new:** see the [changelog](CHANGELOG.md).

## Contents

- [What's inside](#whats-inside)
- [Interactive activities](#interactive-activities)
- [Features](#features)
- [Project structure](#project-structure)
- [Running locally](#running-locally)
- [Deployment](#deployment)
- [Syllabus accuracy](#syllabus-accuracy)
- [Changelog](CHANGELOG.md)
- [Licence](#licence)

## What's inside

| Area | Coverage |
|---|---|
| **Theme A: Concepts** | A1 Computer fundamentals, A2 Networks, A3 Databases, A4 Machine learning |
| **Theme B: Computational thinking** | B1 Computational thinking, B2 Programming (including stacks and queues), B3 Object-oriented programming, B4 Abstract data types (HL only: linked lists, binary search trees, sets, hash tables) |
| **Internal Assessment** | The computational solution: criteria, timeline, per-criterion checklists and a worked exemplar |
| **Paper 1 case study** | A step-by-step method, glossary template and practice questions |
| **Exam technique** | IB command terms, answer structures and common errors |
| **Practice** | 217 practice questions with mark-scheme notes, written with IB command terms |

## Interactive activities

Standalone lesson pages in [`activities/`](activities), linked from the Activities page and from each topic:

| Activity | Syllabus focus |
|---|---|
| [`a1-computer-fundamentals.html`](activities/a1-computer-fundamentals.html) | A1 explorer: GPU, fetch–decode–execute, memory, storage, compression, cloud |
| [`santa-data-escape-room.html`](activities/santa-data-escape-room.html) | A1.2.1–A1.2.2 data representation escape room |
| [`java-for-ib-cs.html`](activities/java-for-ib-cs.html) | Every Theme B point with compiled Java examples |
| [`java-tracing-traps.html`](activities/java-tracing-traps.html) | 10 Java trace questions with step-by-step trace tables |
| [`methods-canteen-till.html`](activities/methods-canteen-till.html) | B2.3.4 functions and modularization (Canteen Till) |
| [`address-book-arrays.html`](activities/address-book-arrays.html) | Paper 2 style question on arrays, scope and linear search |
| [`festive-cs-lab.html`](activities/festive-cs-lab.html) | Year 13 Christmas: Java puzzles, Santa SQL, Secret Santa keys, Elf OOP, decision tree, escape room |

Teacher answer pages are not published in this repository.

## Features

- **Java / Python switch** for every code example
- **SL / HL switch** that hides HL-only questions and the B4 section
- **Progress tracking**: mark sections done and self-mark each question ("Got it" / "Review later"), stored only in the browser's local storage
- **Review filters** to show flagged or untried questions
- Dark mode, keyboard navigation, print-friendly and mobile layouts
- No build step, no dependencies, no tracking

## Project structure

```
.
├── index.html              # The full study site (single page)
├── index-1.html            # Redirect kept so older links still work
├── activities/             # Standalone interactive lesson activities
├── CHANGELOG.md            # Dated list of changes, newest first
├── CLAUDE.md               # Maintenance checklist for every update
└── .github/workflows/
    └── static.yml          # Deploys to GitHub Pages on every push to main
```

## Running locally

No installation is needed. Clone the repository and open `index.html` in a browser:

```bash
git clone https://github.com/phangregina-dev/ib-computer-science-2027.git
cd ib-computer-science-2027
open index.html        # macOS; on Windows use: start index.html
```

## Deployment

Every push to `main` is deployed to GitHub Pages by the workflow in [`.github/workflows/static.yml`](.github/workflows/static.yml).

## Syllabus accuracy

Topic titles, SL/HL teaching hours and HL-only markers were checked on 14 October 2026 against the IB guide for first assessment 2027. Key points: stacks and queues sit in B2.2 (core); B4 covers linked lists, binary search trees, sets and hash tables; the IA is 30 marks (criteria A 4, B 4, C 6, D 12, E 4) with a video of at most 5 minutes; B2.4 sorts are bubble and selection.

Paper 2 mark totals and some detail inside individual topics have not been independently verified. Always check against the official subject guide.

> This is an independent study aid. It is not affiliated with or endorsed by the International Baccalaureate Organization.

## Licence

© 2026 Regina John-Charles. Licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0](LICENSE). You may share and adapt this material for non-commercial use, with credit, under the same licence.
