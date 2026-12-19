# Plan: organization by layers (light version)

Status: not done, by the author's decision on 2026-12-19: it does not make sense at this point of the project. See "Why it was not done".

Noted on 2026-11-18, from the architecture model the user pasted (domain / application / infrastructure / presentation, `index.ts` as the module's public API). Nothing was changed.

## What already exists

- Folders by feature (`src/features/<name>/`), shell in `src/app/`, generic UI in `src/shared/components/`.
- Rules in pure functions with tests (`refine.ts`, `keywords.ts`, `history.ts`, `parseResume.ts`, `parseDescription`).
- AI access isolated (`ai/client.ts`, `ai/providers.ts`).

## What does not apply (no back-end)

React Query, API DTOs and mappers, full `use-cases` and `composition.ts`, URL as state.

## Problems found

- `docs/architecture.md` says a feature does not import from another one, but there are 12 cross imports and an `ai` ↔ `history` cycle:
  - `ai` → `history/history` (`ResumeContent`, `contentOf`) in `chatHistory`, `RefineChatDrawer`, `TailorJobModal`, `TranslateModal`;
  - `history` → `ai` (`compareResumes`, `ResumeComparison`, `types`);
  - `backup` → `history/history`; `pdf-import` (tests) → `pdf`, `cv-editor`.
- `localStorage` access spread around: `useCVStorage`, `useCVHistory`, `chatHistory`, `useAISettings`, `i18n/config`, `LanguageSelector`.

## Tasks (suggested branch: `refactor/module-boundaries`)

- [ ] **A1 (S)** `src/shared/resume/` (resume domain used by several features): move `ResumeContent`, `contentOf`, `compareResumes` and the `JobAnalysis` type. Undoes the `ai` ↔ `history` cycle. Verif.: tsc, tests, no import of `history` inside `ai` and vice versa.
- [ ] **A2 (S)** One `index.ts` per feature with only what other parts use (screen components, hooks, public functions). `app/` and other features import only from `@/features/<name>`.
- [ ] **A3 (XS)** ESLint rule (`no-restricted-imports`, already used in the project) forbidding `@/features/*/*` outside the feature itself. Tests may be an exception.
- [ ] **A4 (M)** Storage port: `shared/storage` with `readJSON` / `writeJSON` (quota, invalid JSON) and each feature with its repository (`cvRepository`, `historyRepository`, `chatRepository`, `settingsRepository`). The hooks use the repository; tests use an in-memory storage.
- [ ] **A5 (S)** Split `domain` and `ui` inside the bigger features (`ai`, `pdf-import`), only where they are already mixed: pure files in `domain/`, components in `ui/`. No empty folder by convention.
- [ ] **Docs** `docs/architecture.md`: layers, import rule and what goes into `shared/`.

Order: A1 → A2 → A3 (each one small, no behavior change); A4 and A5 later, if they still make sense.

## Why it was not done

- The folder structure has already been reorganized, and what this spec proposed brings no gain now.
- The app is small (about 12 thousand lines) and has no back-end. Layers, repositories and `domain/` and `ui/` folders would add complexity without solving a concrete problem.
- It may make sense again if the project grows, for example with a back-end or more features depending on each other.
- The other pending items went to [008](../008-pending-items/spec.md).
