# Changelog — Quiz Mechanic

Most recent changes at the top.

## v0.7 — 2026-12-13
- Chemistry: restated the salt/plants experiment in independent, dependent, and control stems so shuffled items stand alone
- **Ava 2026 Fall** group + AP Biology Exam 4 Form A (50 circled-answer MCQs)
- **Drill (until clear)** mode: one question at a time; correct clears; miss returns later; last few cycle; Practice results can **Drill missed only**
- **2026 Fall Algebra 2** (109 Qs) — midterm study guide step/next-equation + finals + SVG number lines; `boys-2026-fall`
- Runner renders **option-level `svg`** (graph-match choices), not only question-level diagrams
- Algebra 2: add **xy coordinate-plane** graph-match cards for Q48–49 (lines) and Q53–54 (systems)
- Drill: **After answer** Wait / 2s / 3s / 5s / 7s auto-advance (remembers choice; Next still skips wait)
- **2026 Fall English** (159 Qs) — Crucible & Animal Farm; guide + expanded factual character/plot; Part IV practice MC
- **2026 Fall Spanish** — Español 2 midterm first pass (vocab, present/reflexive/progressive, reading T/F, practice MC; picture ID deferred)
- Algebra 2: fix Q29 interval to match official answer key \((-\infty, 10)\); staged TE answer-key audit

## v0.7 — 2026-12-12
- **2026 Fall Chemistry** (47 Qs) — Semester 1 exam review from Kami TE keyed worksheet
- **2026 Fall World History** (100 Qs) — Cherry 2026 study guide practice → MC
- Home page is a **group picker**; quiz/group screens have **← Home** / **← Group** nav buttons
- Groups: `boys-2026-fall` (Chem + WH), `boys-2025-spring` (Math); legacy `kids` / `2026-boys` alias to Fall
- `?group=all` lists every quiz in one flat view
- Bust picker/quiz JSON fetch cache (`no-store` + timestamp) so new cards appear without fighting CDN cache
- **Reload latest** + `APP_BUILD` tag (house-list pattern) for Safari home-screen shortcuts after deploys
- Fix empty home picker: boot `init()` after group meta (TDZ crash on first load)

## v0.6 — 2026-09-12
- Shuffle questions **within each section** on load and Reset (opt out via `disable_question_shuffle`)
- Documented: visible `topic` eyebrow must not spoil answers; use section labels

## v0.5 — 2026-09-12
- Ava 10th-grade group (`?group=ava-10th-grade`) + Campbell AP Biology Ch. 9 cellular respiration practice (60 Qs)
- Ava Exam 1 Form B (50 Qs) — extracted from circled-answer test PDF
- Fix Ava quiz `topic` labels: use section names (not answer keywords) so the UI eyebrow doesn’t spoil choices
- Exam 1 Q48 corrected to peptide bond after Campbell verify

## v0.4 — 2026-09-07
- Quiz groups via `?group=` — CPFO-only picker: `?group=cpfo`; kids math: `?group=kids`
- Manifest `group` field (`cpfo` / `kids`); CPFO cards use a CPFO badge
- *(s95)* Ava group meta added with Ch. 9 quiz ship

## v0.3 — 2026-09-03
- Browser tab: picker/home shows **Quiz Mechanic**; in-quiz tabs still use `{Quiz title} — Quiz Mechanic`
- CPFO Treasury & Investment Management practice exam (200 Qs) + distractor quality rewrite
- Debt management distractor rewrite (related misconceptions)

## v0.2 — 2026-05-24
- Normalize math notation in renderer: `^2` → `²`, `^3` → `³`, `sqrt()` → `√`
- Updated question generation prompt to use Unicode math notation directly

## v0.1 — 2026-05-24
- Initial release: Math Exam Review quiz (55 questions, 9 sections)
- Dynamic SPA fetching quiz JSON at runtime
- Section tabs, instant feedback, progress bar, score card, missed-question review
- GitHub Pages deployment at https://glundahl.github.io/quiz-mechanic/
