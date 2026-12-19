# Todo: build the interface from Ant Design components

Plan: [spec.md](spec.md)

## Phase 1: base
- [x] A1 (M) Install and configure antd (provider, CSS layers, theme, locale, remove daisyUI) + header buttons as a proof
- [x] A2 (S) `FormField` (Form.Item + RHF Controller), autosave and switching resumes

### Checkpoint 1
- [x] User approves the look and the bundle size (otherwise: plan B, the project's own components with Tailwind)

## Phase 2: migrate screens
- [x] A3 (M) AI settings (model Select with search replaces ModelPicker)
- [x] A4 (M) Tailor to a job
- [x] A5 (M) CVForm: personal data, objective, skills
- [x] A6 (M) CVForm: lists
- [x] A7 (M) Sidebar, backup, confirmations, message, language; remove Modal.tsx and Notice.tsx

### Checkpoint 2
- [x] Full flow in the browser, keyboard only included
- [x] Before and after screenshots

## Phase 3: maintain
- [x] A8 (XS) `no-restricted-syntax` rule + docs

### Final checkpoint
- [x] Tests, lint, build, Definition of Done
- [ ] User reviews and commits (`/commit`)

## Implementation notes (2026-11-18)

- Branch `refactor/antd-components`, from `feature/ai-job-tailoring`.
- Checkpoint 1 skipped: the user asked to migrate all components at once.
- Darker button hover and 500 weight text (user request); PT/EN selected with an indigo background.
- Bundle: antd about 354 KB gzip in its own chunk (`antd`). Possible improvement: load the AI windows on demand (React.lazy).
- Old pending issue: the button that opens the list covers the start of the title in the header.
