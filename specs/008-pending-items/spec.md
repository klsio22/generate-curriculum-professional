# Plan: pending items from the finished plans and English documentation

Status: in progress (P1, P6, P7 and P8 done; P2 partly done; P3 to P5 open).

Noted on 2026-12-19. Gathers in one spec what was left from specs 001 to 007. Drafted in Portuguese for review and switched to English when execution started, like all the project's documentation.

## Context

- Specs 001 to 006 are done, but some finished tasks were still unchecked: T0 to T9 of 001 and items in the `todo.md` files of 001, 002 and 004.
- Spec 007 (organization by layers) was not done: the folder structure had already been reorganized and it made no sense at this point of the project.
- `index.html` has a fixed `lang="en"` and does not follow the language chosen in the app.
- The PDF preview uses the browser's viewer inside an iframe: dark background and no zoom or page controls.
- The specs, `specs/README.md`, `HANDOFF.md` and the AI usage doc were in Portuguese, and several files in `docs/` had Portuguese names.

## Tasks

### Spec cleanup

- [x] **P1 (XS)** Title of 005 without "Plano (futuro):" ("Plan (future):").
- [~] **P2 (S)** Check off the finished tasks of 001 (T0 to T9 and `todo.md`), 002 and 004 (`todo.md`), confirming each one in the code or in the PRs. Remove "Spec (próxima PR):" ("Spec (next PR):") from the title of 006.
  - Done during the translation: T0 to T9 of 001 (all checked in its `todo.md`), the 005 refactor item in 004's `todo.md`, and the 006 title.
  - Still open: review checkpoints and the final checkpoint in 001's `todo.md`, and "User reviews and commits" in 002's `todo.md`. They need confirmation from the author, not only from the code.

### App pending items

- [ ] **P3 (XS)** `document.documentElement.lang` follows the chosen language (on start and on change). Verif.: test; switch the language and check the attribute in the browser.
- [ ] **P4 (M)** Preview with its own viewer using `pdfjs-dist` (already used in the import): light background (#F4F4F5), shadow on the page and a zoom and page pill (- 100% + | Page 1/2). Verif.: tsc, tests, compare with the current preview in a screenshot.
- [ ] **P5 (user)** Test "Tailor to a job" and the ATS "Fix with AI" with a real OpenRouter key.

### English documentation

- [x] **P6 (M)** Translate into English specs 001 to 008 (`spec.md` and `todo.md`), `specs/README.md`, `specs/HANDOFF.md` and the AI usage doc. App labels and quotes in Portuguese stay as they are, with the English text next to them.
- [x] **P7 (S)** Rename the Portuguese named files in `docs/` and fix the links: `arquitetura.md` → `architecture.md`, `componentes.md` → `components.md`, `dependencias.md` → `dependencies.md`, `ia-adaptacao-vaga.md` → `ai-job-tailoring.md`, `importar-pdf.md` → `pdf-import.md`, `uso-de-ia.md` → `ai-usage.md`.
- [x] **P8 (XS)** `open-pr` skill: PR description in English. Old PRs stay in Portuguese.

## Author decisions (2026-12-19)

- All project documentation is in English. Plans are drafted in Portuguese for review and switched to English when execution starts.
- Rename the files in `docs/` (P7) and write PR descriptions in English (P8).
- P6 to P8 were done on the `docs/specs-folders` branch, because `main` did not have the numbered spec folders yet. P3 and P4 go to a new branch.

## Out of scope

- Organization by layers (007, not done).
- Repository standards (`CONTRIBUTING.md`, templates, Dependabot, coverage in CI): they stay in the handoff's "Next steps".
