# Maintaining this repository

Regina's public IB Computer Science study site (first assessment 2027). Live at https://ibcs.hueofhope.com and https://phangregina-dev.github.io/ib-computer-science-2027/. Every push to `main` goes live.

Keep the repository organised and up to date with **every** change. A change is not finished until all the steps below that apply are done.

## Where things go

- `index.html`: the whole study site (single page, hash routing: `#home`, `#activities`, `#a1` … `#b4`, `#ia`, `#case`, `#exam`).
- `activities/`: one self-contained HTML file per lesson activity. File names in lowercase kebab-case, e.g. `festive-cs-lab.html`.
- `index-1.html`: redirect for old links. Leave it alone.
- Never commit teacher answer pages, mark schemes, model solutions or student data. The site is public. Publish student versions only.

## Checklist for a new or changed activity

1. Put the student version in `activities/`.
2. Check every SL/HL label and statement code against the syllabus tables on the topic pages in `index.html` (e.g. GROUP BY is A3.3 HL extra, decision trees are A4.3 HL, recursion is B2.4 HL, queues are B2.2 core).
3. Add or update its card on the Activities page (`<section class='page' id='activities'>`): tag, statement codes, short description, **Hand in** line, open link.
4. Add a link in the "Interactive activities for this topic" box on each topic page it covers (create the box after the page's `class='sub'` paragraph if missing).
5. Update the homepage "New:" banner if it is new.
6. Add a row to the activities table in `README.md`, and update **Project structure** if files or folders change.
7. Add a dated entry at the top of `CHANGELOG.md` describing what students will notice.
8. Check the page loads without errors on desktop and phone widths.

## Commits and branches

- Clear, specific commit messages in the form `Area: what changed`, e.g. `Activities page: add Festive CS Lab card`.
- Push finished work to `main`. If a branch was used, delete it once merged so only `main` and branches with unfinished work remain.
- Do not commit `.DS_Store`, editor folders or other files listed in `.gitignore`.

## Writing style

- Plain British English, short sentences, suitable for students who are not native English speakers.
- Questions use IB command terms; Java is the class language, but site code examples are shown in both Java and Python.
