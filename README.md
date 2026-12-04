# IB Computer Science 2027

A free, single-page study site for the **new IB Diploma Computer Science course** (first assessment May 2027), covering SL and HL. Code examples use Python; the IB sets Paper 2 in both Python and Java versions, and your school chooses one.

## What's inside

- **Theme A (Concepts):** A1 Computer fundamentals, A2 Networks, A3 Databases, A4 Machine learning
- **Theme B (Computational thinking):** B1 Computational thinking, B2 Programming (including stacks and queues), B3 Object-oriented programming, B4 Abstract data types (HL only: linked lists, binary search trees, sets, hash tables)
- **Internal Assessment:** the computational solution — criteria, schedule, video and checklist
- **Paper 1 case study:** a step-by-step method and glossary template
- **Exam technique:** command terms, answer structures and common errors
- **84 practice questions** with mark-scheme notes (24 are HL only), including a Java section on B2.3.4 functions and modularization

## Interactive activities

The **Activities** page links to five lesson activities, kept as standalone pages in `activities/`:

- `a1-computer-fundamentals.html` — A1 explorer (GPU, fetch–decode–execute, primary memory, storage, compression, cloud)
- `java-for-ib-cs.html` — every Theme B point with compiled Java examples
- `java-tracing-traps.html` — 10 Java trace questions with step-by-step trace tables
- `methods-canteen-till.html` — B2.3.4 methods lesson (Canteen Till)
- `address-book-arrays.html` — guided Paper 2 question on arrays, scope and linear search

Each topic page (A1, B2, B3, B4) also links to its activities. Teacher answer pages are not published here.

## Features

- **SL / HL switch** hides HL-only questions and the B4 section
- **Progress tracking** — mark each section done and self-mark every practice question ("Got it" / "Review later"); saved in your browser only
- **Review filters** to show just the questions you flagged or haven't tried
- **Dark mode**, keyboard-friendly navigation, print-friendly layout, mobile layout
- No build step, no dependencies, no tracking

## Run it

Open `index.html` in a browser. To publish, enable **GitHub Pages** (the included workflow in `.github/workflows/static.yml` deploys the repo on every push to `main`).

`index-1.html` is a small redirect kept so older links still work.

## Note

This is an independent study aid and is not affiliated with or endorsed by the International Baccalaureate. Check the official subject guide for the authoritative syllabus.

### Syllabus check (14 October 2026)

Topic titles, SL/HL teaching hours and HL-only markers were checked against a copy of the IB guide for first assessment 2027 and two further summaries. Corrections made: stacks and queues moved from B4 to B2.2 (core); B4 now covers linked lists, binary search trees, sets and hash tables; IA is 30 marks (criteria A 4, B 4, C 6, D 12, E 4) with a video of at most 5 minutes; B2.4 sorts are bubble and selection; B3 rows follow the guide's numbered points. Not independently verified: Paper 2 mark totals and some detail inside individual topics — compare with your teacher's copy of the guide.
