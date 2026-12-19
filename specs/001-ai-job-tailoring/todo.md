# TODO: Tailor a resume to a job with AI

Full plan: [spec.md](spec.md). Branch: `feature/ai-job-tailoring` (PR stacked on `chore/update-dependencies`, PR #6).

## Phase 1: Foundation
- [x] T0 (M) Reorganize src/ by feature: only main.tsx at the root; app/, features/ (cv-editor, pdf, backup, ai), shared/, styles/, types/; @/ alias; remove assets/react.svg; update README and docs (its own commit, no behavior change)
- [x] T1 (XS) Vitest: devDependency, `test` script, one trivial test passing
- [x] T2 (M) AI client and settings: types, client, useAISettings, AISettingsModal, Modal (footer/size/a11y), header button, i18n; "Test connection" with OpenRouter

### Checkpoint 1
- [x] `npm test`, `npm run lint`, `npm run build` ok
- [~] Real connection with OpenRouter: CORS and the invalid key error checked in the browser; testing with a real key is still pending (user)
- [ ] Review with the user

## Phase 2: Main flow
- [x] T3 (M) Job analysis: prompt, extractJSON/parseJobAnalysis (+ retry), TailorJobModal step 1
- [x] T4 (M) Tailored resume: prompt, mergeTailoredCV (anti-invention guards), addCV, meta field, step 2

### Checkpoint 2
- [x] Flow job → new resume → PDF working; base untouched (with a simulated API in the browser)
- [ ] Review with the user

## Phase 3: Quality of the result
- [x] T5 (S) Keyword coverage (features/ai/keywords.ts + panel)
- [x] T6 (S) PDF metadata and file name
- [x] T7 (S) Before/after review by section
- [x] T8 (S) Docs (docs/ai-job-tailoring.md, README, en texts)
- [x] T9 (M) Clear backup: "Save backup"/"Restore backup" in an explanatory menu; restore with a preview and the "Add" (default) or "Replace everything" option; accessible feedback instead of alert(); features/backup/backup.ts + tests; docs/import-export-json.md (independent of the AI, can be done after T2)

### Final checkpoint
- [ ] Acceptance criteria and Definition of Done (.claude/references/definition-of-done.md)
- [ ] Open the PR of `feature/ai-job-tailoring`

## Issues found
- [ ] Test the full flow with a real OpenRouter key (user)
- [x] Sidebar: button inside a button in the resume list (invalid HTML, accessibility issue; it already existed)
- [x] `npm audit`: new alert in picomatch (a Vite/ESLint dependency, development only), no fixed version yet
- [ ] `index.html` with a fixed `lang="en"`; it should follow the chosen language
