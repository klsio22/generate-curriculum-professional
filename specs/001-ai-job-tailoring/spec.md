# Plan: Tailor a resume to a job with AI (through an API, no back-end)

Status: OK, done in [#7](https://github.com/klsio22/generate-curriculum-professional/pull/7). Tasks in [todo.md](todo.md).

## Context

Today the app is 100% local (React + Vite, data in `localStorage`) and only edits and exports resumes by hand. The goal: the user pastes the **full description of a job posting**, and an external AI (through an API, called straight from the browser with the user's own key, BYOK) reads the posting and the **base resume** and generates a **new tailored resume**, with the posting's keywords spread naturally, without inventing experience. It also fills in the PDF metadata and the file name.

Decisions already made with the user:
- No back-end: BYOK, key stored locally.
- Provider to validate first: **OpenRouter** (generic code, compatible with any API in the OpenAI format; Gemini as a preset).
- Add **Vitest** (devDependency only) for the pure logic.
- `specs/` folder ignored by git (like `.claude/`).
- The package update already done stays as it is (no majors).

## Step 0: Git / PRs (before implementing)

1. On the current branch `chore/update-dependencies`:
   - Add `specs/` to `.gitignore` (next to the `.claude/` already added).
   - Commit 1: `chore: update dependencies within semver ranges and fix audit vulnerabilities` (`package-lock.json`).
   - Commit 2: `chore: ignore local Claude Code and planning folders` (`.gitignore`).
   - `git push -u origin chore/update-dependencies` and `gh pr create --base main` (title and description in Portuguese: what changed, 16 → 0 vulnerabilities, build and lint ok, pending majors listed).
2. Create the branch `feature/ai-job-tailoring` **from `chore/update-dependencies`**. At the end, open a **stacked** PR with `--base chore/update-dependencies`; when the user merges the dependencies PR into `main`, GitHub retargets the base to `main` automatically (if the base branch is deleted on merge), or I retarget it with `gh pr edit --base main`.
3. Generate `specs/plan.md` and `specs/todo.md` (output of the planning-and-task-breakdown skill) with the content of this plan.

## Architecture decisions

- **One client in the OpenAI format** (`POST {baseUrl}/chat/completions`, `Authorization: Bearer`), with presets:
  - OpenRouter: `https://openrouter.ai/api/v1` (plus the `HTTP-Referer` and `X-Title` headers)
  - Gemini: `https://generativelanguage.googleapis.com/v1beta/openai`
  - Custom: any baseUrl (e.g. local Ollama).
  The model is a free field, with a button that lists models through `GET {baseUrl}/models`.
- **Two calls**: (1) job analysis → `JobAnalysis` JSON; (2) tailoring → JSON in the `CVData` format. Uses `response_format: { type: 'json_object' }`, tolerant extraction of ```json fences, and 1 retry if the JSON is invalid.
- **Guard against invention in code, not only in the prompt** (`mergeTailoredCV`): contact data, company names, job titles, institutions, dates and `id`s always come from the base resume. The AI may only rewrite texts (objective, `jobTitle`, descriptions, achievements, skills, soft skills) and reorder or omit existing items; items with an unknown `id` are dropped.
- **Never changes the original**: the result is saved as a new `SavedCV` ("<base title>: <job>"), with an optional `meta`.
- **New optional field** in `SavedCV` (`src/types/cv.ts`): `meta?: { targetJob?: string; company?: string; keywords?: string[]; sourceCvId?: string; createdByAI?: boolean }`. Compatible with the current import and export (`sanitizeImportedCV` already spreads `...candidate`).
- **Keyword counting is done in code** (no AI), case and accent insensitive, with support for terms such as `C#`, `Node.js`, `CI/CD`.
- **API key**: `localStorage` (`ai-settings`), `type="password"` field, privacy notice, "Forget key" button, never logged to the console.

## Folder structure (T0)

Problem: the root of `src/` mixes the entry point (`main.tsx`) with the main component (`App.tsx`), the global CSS (`index.css`) and the types (`types.ts`); the components all sit in one folder, without separating what belongs to each feature. With AI and backup coming, this only gets worse.

Proposal: **only `main.tsx` at the root of `src/`**, and the rest organized **by feature** (`features/`), with shared code in `shared/`. Inside each feature the files stay flat (no subfolders with a single file). Imports use the `@/` alias (e.g. `@/features/pdf/CVDocument`) instead of `../../`.

```
src/
├── main.tsx                     ← only file at the root (mounts the app)
├── app/                         ← glue between features: layout and modals
│   ├── App.tsx
│   └── AppHeader.tsx
├── features/
│   ├── cv-editor/               ← edit and manage resumes
│   │   ├── CVForm.tsx
│   │   ├── Sidebar.tsx
│   │   ├── useCVStorage.ts
│   │   └── defaultCV.ts
│   ├── pdf/                     ← generate and preview the PDF
│   │   ├── CVDocument.tsx
│   │   ├── PDFPreview.tsx
│   │   ├── pdfStyles.ts
│   │   └── textUtils.ts
│   ├── backup/                  ← (T9) save and restore a backup
│   │   ├── backup.ts (+ .test.ts)
│   │   └── RestoreBackupModal.tsx
│   └── ai/                      ← (T2 to T7) tailor to a job
│       ├── AISettingsModal.tsx
│       ├── TailorJobModal.tsx
│       ├── useAISettings.ts
│       ├── client.ts (+ .test.ts)
│       ├── prompts.ts
│       ├── parse.ts (+ .test.ts)
│       ├── keywords.ts (+ .test.ts)
│       └── types.ts
├── shared/
│   └── components/              ← generic UI, no business rules
│       ├── Modal.tsx
│       └── LanguageSelector.tsx
├── i18n/                        ← unchanged
│   ├── config.ts
│   └── locales/ (pt-BR.ts, en.ts)
├── styles/
│   └── index.css                ← global CSS (was at the root)
└── types/
    └── cv.ts                    ← resume types (was src/types.ts)
```

Who depends on whom (arrows point to what is imported; a feature does not import another feature, only `shared/` and `types/`; `app/` puts everything together):

```mermaid
flowchart TD
    main["main.tsx"] --> app["app/<br/>App.tsx · AppHeader.tsx"]
    main --> i18n["i18n/"]
    main --> styles["styles/index.css"]

    app --> editor["features/cv-editor"]
    app --> pdf["features/pdf"]
    app --> backup["features/backup (T9)"]
    app --> ai["features/ai (T2 to T7)"]

    editor --> shared["shared/components<br/>Modal · LanguageSelector"]
    backup --> shared
    ai --> shared
    app --> shared

    editor --> types["types/cv.ts"]
    pdf --> types
    backup --> types
    ai --> types
```

T0 changes:
- `git mv` of each file to its new place (keeps the history) and import fixes.
- `@/` → `src/` alias in `vite.config.ts` (`resolve.alias`) and `tsconfig.app.json` (`paths`); Vitest inherits it from Vite.
- `main.tsx` imports `@/styles/index.css` and `@/app/App`.
- Remove `src/assets/react.svg` (leftover from the Vite template, unused).
- Update the folder tree in `README.md`, `docs/architecture.md` and `docs/components.md`.
- No behavior change: it only moves files.

## Files (new and changed)

Paths already in the new T0 structure.

New:
- `src/features/ai/types.ts`: `AISettings`, `AIProviderPreset`, `JobAnalysis`, `KeywordItem { term, category, priority }`.
- `src/features/ai/client.ts`: `chatJSON(settings, messages, { signal })`, `listModels`, `testConnection`; maps errors (401 invalid key, 402/429 quota, network or CORS failure, timeout) to i18n messages.
- `src/features/ai/prompts.ts`: `buildAnalysisMessages(jobDescription)`, `buildTailorMessages(baseCV, analysis, language)`.
- `src/features/ai/parse.ts`: `extractJSON`, `parseJobAnalysis`, `mergeTailoredCV(base, aiOutput)`.
- `src/features/ai/keywords.ts`: `computeKeywordCoverage(cv, keywords)` → count per term and the sections where it appears.
- `src/features/ai/useAISettings.ts`: read, save and clear the settings.
- `src/features/ai/AISettingsModal.tsx`: provider, baseUrl, key, model, "Test connection".
- `src/features/ai/TailorJobModal.tsx`: job textarea (limit about 15k characters), base resume selection (default: the active one), output language (default: the job's language), progress per step, result (analysis, coverage, before/after), "Save as a new resume".
- `*.test.ts` tests next to `parse.ts`, `keywords.ts`, `client.ts` (mocked fetch).

Changed:
- `src/shared/components/Modal.tsx`: optional `footer`, `size` and `aria-labelledby`/initial focus props, keeping the current confirmation use intact.
- `src/features/cv-editor/useCVStorage.ts`: `addCV(cv: SavedCV)` reusing the existing `CREATE` action (it already selects the new CV; the `reset` `useEffect` in `App.tsx` loads the form).
- `src/app/AppHeader.tsx`: "Tailor to a job" (`Sparkles` icon) and "AI settings" (`Settings`) buttons, in the desktop and mobile versions; `fileName` uses `meta` when present.
- `src/features/pdf/CVDocument.tsx`: `<Document title author subject keywords language>` from `data` and `data.meta`.
- `src/app/App.tsx`: state of the two new modals.
- `src/types/cv.ts`, `src/i18n/locales/pt-BR.ts`, `src/i18n/locales/en.ts`: the `meta` field and the `ai.*` keys.
- `package.json`: `vitest` in devDependencies and the `"test": "vitest run"` script.
- `docs/ai-job-tailoring.md` (new) and `README.md` (row in the features table).

## Tasks

### Phase 1: Foundation
- [x] **T0 (M) Reorganize the folder structure.** See the "Folder structure (T0)" section. Its own commit (`refactor: reorganize src by feature`), with no behavior change. Acceptance: only `main.tsx` at the root of `src/`; imports with `@/`; the app works the same. Verif.: `npm run build`, `npm run lint`; manual: edit, switch resumes, generate the PDF, import and export. *First on purpose: the next tasks already create files in the right place.*
- [x] **T1 (XS) Vitest.** Install `vitest`, `test` script, one trivial test. Acceptance: `npm test` runs and passes. Verif.: `npm test`, `npm run build`.
- [x] **T2 (M) AI client and settings (end to end slice).** `types.ts`, `client.ts`, `useAISettings.ts`, `AISettingsModal.tsx`, `Modal` changes, header button, i18n. Acceptance: save provider, key and model; "Test connection" with OpenRouter shows success or a readable error (invalid key, no network); "Forget key" clears it. Verif.: client tests with mocked fetch; manual test with a real OpenRouter key. *High risk (CORS, formats), so first on purpose.*

**Checkpoint 1:** build, lint and tests ok; real connection with OpenRouter working; review with the user.

### Phase 2: Main flow
- [x] **T3 (M) Job analysis.** `prompts.ts` (analysis), `parseJobAnalysis`, `TailorJobModal` step 1. Acceptance: paste a job → list of keywords by category and priority, job title, company and seniority; invalid JSON triggers a retry and then a clear error. Verif.: tests of `extractJSON`/`parseJobAnalysis`; manual with 2 real job postings.
- [x] **T4 (M) Generate and save the tailored resume.** Tailoring prompt, `mergeTailoredCV`, `addCV`, `meta` field, step 2 of the modal. Acceptance: generates a new resume that is selected automatically, base untouched; contact, companies, dates and ids identical to the base even if the AI tries to change them; invented items dropped. Verif.: `mergeTailoredCV` tests with "malicious" AI output; manual.

**Checkpoint 2:** full flow (job → new resume → PDF) working with OpenRouter; review with the user.

### Phase 3: Quality of the result
- [x] **T5 (S) Keyword coverage.** `keywords.ts` and a panel in the modal (covered ✓ with count, missing ✗ with the hint "add it to the base resume if you master it"). Verif.: tests with accents, `C#`, `Node.js`, `CI/CD`.
- [x] **T6 (S) PDF metadata and file name.** `CVDocument` and `AppHeader`. Acceptance: the exported PDF shows title, author, subject and keywords in its properties; a name like `Name_JobTitle_Company.pdf`. Verif.: open the PDF properties.
- [x] **T7 (S) Before/after review.** Comparison by section (objective, skills, each experience) before saving; "Save" and "Discard" buttons.
- [x] **T8 (S) Documentation.** `docs/ai-job-tailoring.md` (how to get a key, privacy, limitations), README, check the `en` texts.
- [x] **T9 (M) Clear backup (formerly "Import/Export JSON").** Independent of the AI; can be done any time after T2 (reuses the `Modal` with `footer`). Details in the "Resume backup" section below. Acceptance: (1) a lay user understands what the buttons are for without knowing what JSON is; (2) importing never deletes resumes without explicit confirmation; (3) feedback without `alert()`, announced by screen readers. Verif.: tests of `mergeImportedCVs` (repeated ids, empty list); manual: backup → clear data → restore; keyboard only navigation; NVDA/Orca reads the result.

**Final checkpoint:** all acceptance criteria and the Definition of Done; open the stacked PR of `feature/ai-job-tailoring`.

## Resume backup (T9)

Problem: "Import JSON" and "Export JSON" are technical terms; the user does not know what the file is or what it is for. Also, **importing today replaces all current resumes without confirmation** (`importCVs` → `RESET` action in `src/hooks/useCVStorage.ts`) and the feedback uses `globalThis.alert` (`src/App.tsx`).

Changes:
- **Names that say what they do:** "Export JSON" → **"Save backup"**; "Import JSON" → **"Restore backup"** (pt-BR: "Salvar backup" / "Restaurar backup"). Group both in a **"Backup"** menu in the header, freeing space for the AI buttons.
- **A short explanation in the menu or button itself** (visible text plus `aria-describedby`, not only `title`): "Downloads a file with all your resumes. Use it to keep a copy or to move them to another browser or computer." and "Opens a backup file saved before."
- **Why it matters:** the data lives only in this browser; clearing the browser data deletes the resumes. Show this in the Backup menu (one line) and in the documentation.
- **Restore with confirmation:** a modal showing what is in the file (how many resumes, titles, backup date `exportedAt`) and two options:
  - **"Add to my resumes"** (default, safe): merges with the current ones; resumes with a repeated `id` get a new `id` and the title gets "(restored)". New function `mergeImportedCVs` in `useCVStorage`.
  - **"Replace everything"** (destructive, red button): the current behavior, with the text "The N current resumes will be deleted".
- **Accessible feedback:** replace the `alert()` calls with an on-screen notice with `role="status"`/`aria-live="polite"` (success) and `role="alert"` (error), with clear messages ("This file is not a backup from this app").
- **File name in Portuguese:** `resume-backup-YYYY-MM-DD.json` → `curriculos-backup-YYYY-MM-DD.json` (en keeps `resume-backup-…`). The import keeps accepting both.
- Move `sanitizeImportedCV` and the parsing from `src/app/App.tsx` to `src/features/backup/backup.ts` (with tests), making `App` smaller.

Files: `src/app/App.tsx`, `src/app/AppHeader.tsx`, `src/features/cv-editor/useCVStorage.ts`, `src/features/backup/backup.ts` (new) and its test, `src/features/backup/RestoreBackupModal.tsx` (new), `pt-BR`/`en` locales, `docs/import-export-json.md`.

## Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| CORS or a different format in some provider (e.g. Gemini's OpenAI endpoint) | Medium | Validate with OpenRouter first (T2); network error mapped to a clear message; "Custom" preset. |
| AI returns invalid JSON or JSON outside the schema | High | `response_format`, tolerant extraction, validation, 1 retry. |
| AI invents experience or skills | High | `mergeTailoredCV` forces the factual fields from the base, an explicit prompt and a review before saving. |
| Key exposed (XSS, extensions) | Medium | On-screen notice, "Forget key", never logged; documented. |
| Longer tailored text breaks the PDF layout | Low | Length limits in the prompt; review in the existing preview. |
| Race between `skipSaveRef` and `reset` when switching to the new CV | Low | Reuse the existing `CREATE` action and `reset` effect; manual test. |
| Restoring a backup deletes the current resumes without warning (current behavior) | High | T9: confirmation with a preview of the file and "Add" as the default option instead of "Replace". |

## Overall verification

- `npm test`, `npm run lint`, `npm run build` on every task.
- `npm run dev`: set up OpenRouter with a real key → paste a real job posting → check analysis, coverage, before/after → save → the new resume shows up in the sidebar, base untouched → download the PDF and check the metadata and the file name.
- Save a backup and restore it (with both "Add" and "Replace") using a resume that has `meta`, to ensure compatibility; also restore an old backup (`resume-backup-…json`).

## Out of scope (next plans)

General UI and accessibility improvements (beyond the T9 backup), multiple PDF templates, import from GitHub or LinkedIn, major package updates.
