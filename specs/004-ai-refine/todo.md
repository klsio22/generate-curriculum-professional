# TODO: Translation, history and an AI adjustment chat

Plan: [spec.md](spec.md). Standard verification for each task: `npx tsc -b`, `npm run lint`, `npm test`, `npm run build`, Sonar on the changed files.

## Phase 1: Language and translation (`feature/resume-translation`)

- [x] **T1 (M) Language per resume.** `locale` field in `CVData` (the name `language` would be confused with the Languages section); PT/EN selector in the "Document name" card; `CVDocument` and `pdfMetadata` use the resume's language (default: the interface language); backup and PDF import fill in the field.
  - Acceptance: a resume in EN downloaded with the interface in PT comes out with titles and metadata in English; old resumes and backups still open the same.
  - Verif.: tests of `pdfMetadata` and of the backup; PDF import round trip test in EN.
  - Files: `types/cv.ts`, `CVDocument.tsx`, `pdfMetadata.ts`, `App.tsx`, `backup.ts`.
  - Depends on: nothing.

- [x] **T2 (M) Translate a resume.** "Translate to English / Portuguese" item in the list's ⋯ menu; translation prompt (job titles, courses, languages, spelled out dates; proper names kept); `mergeTranslatedCV` with guards (same ids and items, company, institution and contact from the original); before/after review; saved as a copy with `locale` and `meta.sourceCvId`.
  - Acceptance: no text in the old language is left in the translatable fields; companies and institutions equal to the original; the original does not change.
  - Verif.: merge tests (extra ids dropped, protected fields); manual with a real resume PT → EN → PT.
  - Files: `ai/prompts.ts`, `ai/parse.ts`, `ai/translateResume.ts` (new), `ai/TranslateModal.tsx` (new), `Sidebar.tsx`.
  - Depends on: T1.

- [x] **T3 (S) Tailor without mixing languages.** When the output language differs from the base resume's language, tailoring also translates the protected fields (same rules as T2); the saved resume gets `locale`.
  - Acceptance: a PT resume tailored to an EN job comes out entirely in English, with the same anti-invention guards.
  - Verif.: merge test with a different language; manual with a real job posting in English.
  - Files: `ai/jobTailoring.ts`, `ai/parse.ts`, `ai/TailorJobModal.tsx`.
  - Depends on: T2.

### Checkpoint 1
- [x] Standard verification ok; PT → EN flow checked in the browser with a simulated AI
- [x] Check with a real key (user)
- [x] PR #12 `feature/resume-translation` opened
- [x] Review and merge of #12 (user)

## Phase 2: History (`feature/ai-history`)

- [x] **T4 (M) Record AI events.** `useCVHistory` (key `cv-history`, limit of 20 per resume); tailoring and translation write the entry (before/after, changes, job, analysis, coverage, missing keywords, model); deleting a resume deletes its history; backup v2 with history, also reading v1.
  - Acceptance: after tailoring, the entry exists with everything the result screen showed; an old backup restores without errors.
  - Verif.: hook tests (limit, deletion) and backup v1/v2 tests.
  - Files: `cv-editor/useCVHistory.ts` (new), `backup/backup.ts`, `App.tsx`, `ai/TailorJobModal.tsx`.
  - Depends on: T3.

- [x] **T5 (M) History screen.** "History" item in the ⋯ menu; `Drawer` with a timeline; each entry opens the before/after by section (reusing the comparison from `TailorResultView`), the job and the keywords; "Restore this version" creates a new entry instead of deleting.
  - Acceptance: you can see what the AI changed in each tailoring and go back to a previous version; keyboard and screen reader navigation.
  - Verif.: manual: tailor, edit by hand, restore; check that the restore also becomes an entry.
  - Files: `cv-editor/HistoryDrawer.tsx` (new), `ai/TailorResultView.tsx` (extract the comparison), `Sidebar.tsx`, i18n.
  - Depends on: T4.

### Checkpoint 2
- [x] Standard verification ok; history checked in the browser with a simulated AI (backup v1/v2 covered by tests)
- [x] PR #13 `feature/ai-history` opened, stacked on #12
- [x] Review and merge (user)

## Phase 3: Adjustment chat (`feature/ai-refine-chat`)

- [x] **T6 (M) Chat engine.** `refineResume(settings, cv, messages, { job, declaredFacts })` → `{ reply, patch, declaredFacts }`; prompt with the current resume, the job (if any) and the declared facts as user data; `patch` applied by `mergeTailoredCV`; only the latest messages go in the request.
  - Acceptance: an adjustment request returns a valid proposal; a request to invent something not declared does not get into the resume.
  - Verif.: tests of parsing and merging the `patch`, of declared facts and of cutting old messages.
  - Files: `ai/prompts.ts`, `ai/parse.ts`, `ai/refineResume.ts` (new), `types/cv.ts`.
  - Depends on: T4.

- [x] **T7 (M) Chat panel.** "Adjust with AI" button on the open resume; `Drawer` on the right with the messages; each proposal shows as a before/after with "Apply" / "Discard"; applying writes to the history; new facts show up flagged, with the option to also add them to the base resume.
  - Acceptance: an applied adjustment shows up in the form and in the preview and can be undone through the history.
  - Verif.: manual with a real key (adjust the summary, declare a new skill); keyboard and screen reader.
  - Files: `ai/RefineChatDrawer.tsx` (new), `App.tsx`, `AppHeader.tsx`, i18n.
  - Depends on: T5, T6.

- [x] **T8 (S) "I have this" shortcut.** In the missing keywords (tailoring result and history), each one gets "I have this", which opens the chat with a ready message to complete ("I have experience with X: …").
  - Acceptance: starting from a gap in the job, the user reaches the adjusted resume without typing the whole context.
  - Verif.: manual from a tailoring with missing keywords.
  - Files: `ai/TailorResultView.tsx`, `cv-editor/HistoryDrawer.tsx`, `ai/RefineChatDrawer.tsx`.
  - Depends on: T7.

### Checkpoint 3
- [x] Standard verification ok; flow job → tailoring → gap → chat → apply checked in the browser with a simulated AI
- [x] Docs: `docs/ai-job-tailoring.md`, `docs/components.md`, README
- [x] PR #14 `feature/ai-refine-chat` opened, stacked on #13
- [x] Check the three steps with a real key (user)
- [x] Review and merge of #12 → #13 → #14 (user)

## Noted issues
- [x] Names of translated copies pile up suffixes ("Name (Português) (English)"): replace the previous language suffix instead of adding (done in #14)
- [x] History of copies made before #13 is empty (expected; there is no way to rebuild it)
- [x] Refactor the functions that build JSX inside components: done in [005-code-structure](../005-code-structure/spec.md)
- [ ] Preview with its own viewer (`pdfjs-dist`, already used in the import) instead of the browser's native viewer: light background (#F4F4F5) with a shadow on the page, and the zoom and page pill (- 100% + | Page 1/2) asked for before. The current dark background comes from Chrome's viewer inside the iframe and cannot be changed with CSS. Moved to [008](../008-pending-items/spec.md) (P4).
