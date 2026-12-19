# Plan: build the interface from Ant Design components

Status: OK, done in [#8](https://github.com/klsio22/generate-curriculum-professional/pull/8). Tasks in [todo.md](todo.md).

## Overview

Today every screen builds `<button>`, `<input>`, `<label>`, `<select>` and `<textarea>` by hand, copying the same Tailwind classes:

| File | Lines | `<button>` | `<input>` | `<label>` | `<select>` | `<textarea>` |
|---|---|---|---|---|---|---|
| `cv-editor/CVForm.tsx` | 570 | 8 | 27 | 35 | 0 | 8 |
| `ai/AISettingsModal.tsx` | 460 | 6 | 6 | 7 | 1 | 0 |
| `ai/TailorJobModal.tsx` | 396 | 9 | 0 | 3 | 2 | 1 |
| `cv-editor/Sidebar.tsx` | 181 | 8 | 0 | 0 | 0 | 0 |
| others (header, backup, modal, notice...) | | 15 | 3 | 2 | 0 | 0 |

In `CVForm` alone, the same field class appears 27 times, and there are repeated constants in different files (`inputClass`, `fieldClass`, `primaryButton`, `secondaryButton`, `confirmClass`, `itemClass`).

Goal: use **Ant Design 6** (`antd@6.7.1`, compatible with React 19) for buttons, fields, labels, modals and notices, and keep Tailwind only for layout (grids, spacing, header, PDF preview).

## Why Ant Design (and what it costs)

Gains:
- `Form.Item` wires label, hint, error and `aria-*` by itself.
- `Select` with search and a virtual list: replaces the hand-made `ModelPicker` (478 models), with `optionRender` to show name, "Free" and context.
- `Input.Password` brings the show/hide button for the key; `Modal` already has focus trapping, Escape and focus return; `App.useApp().message` replaces `Notice`; `Alert`, `Tag`, `Dropdown`, `Popconfirm` replace notices, badges, the backup menu and confirmations.
- antd's own pt-BR / en locale, switched together with i18n.

Costs (measured in task A1 before going on):
- **App size:** antd adds weight to the main bundle (estimate: a few hundred KB before gzip, only with the components used). Today the main bundle is small and the PDF sits in a separate 1.2 MB chunk.
- **The look changes:** the app takes on antd's look. The theme (`ConfigProvider`) uses the current indigo (`#4f46e5`) as the primary color and the same border radius, to stay close.
- **Living with Tailwind 4:** Tailwind uses `@layer`; antd's styles, outside any layer, would win over the utility classes. Solution: antd's `StyleProvider layer` and the order `@layer theme, base, antd, components, utilities;` in `index.css`.
- **react-hook-form:** antd fields do not expose the native `<input>` through `ref` the way `register()` expects. `CVForm` switches to `Controller` through a helper component, without changing the form library (autosave depends on RHF).

## Architecture decisions

- **Dependencies:** `antd` and `@ant-design/cssinjs` (for `StyleProvider`). Remove `daisyui`: it is installed, but no component uses its classes.
- **One provider** in `src/app/AntdProvider.tsx`: `StyleProvider layer`, `ConfigProvider` (theme and locale from the i18n language) and antd's `<App>` (for `message` and `modal`).
- **Project components on top of antd**, in `src/shared/components/`, only where there is real repetition:
  - `FormField` (`Form.Item` + RHF `Controller`): `<FormField name="email" label={t('form.email')} control={control} />`, with `as="textarea"` when needed. Calls the autosave on `onBlur`, as today.
  - `RepeatableItem` + `AddItemButton` (cv-editor): a card (`Card`) with a remove button, for education, experience, projects and references.
- **Modal:** the project's own `Modal` is replaced by antd's. Confirmations (`confirmVariant="danger"`) become `modal.confirm` or `Popconfirm`.
- **Lint rule:** `no-restricted-syntax` (built into ESLint) forbids raw `<button>`, `<input>`, `<select>`, `<textarea>` and `<label>` in `src/app/` and `src/features/` (except `features/pdf/`), pointing to antd.
- **Tests:** the current logic tests stay. Screen flows are checked in the browser with Playwright, as in the previous tasks.

## Tasks

### Phase 1: base (high risk first)
- **A1 (M) Install and configure antd.** `antd`, `@ant-design/cssinjs`, `AntdProvider`, CSS layers, indigo theme, pt-BR/en locale, remove `daisyui`. Proof of concept: replace the 3 buttons in `AppHeader`. Acceptance: Tailwind classes still apply on top of antd; switching the language changes antd's locale; bundle size measured and reported. Verif.: build, screenshot.
- **A2 (S) `FormField` with react-hook-form.** Acceptance: typing, switching resumes (`reset`) and the autosave on `onBlur` work as today. Verif.: Playwright: edit a field → switch resume → go back → value saved.

**Checkpoint 1:** you see the look and the bundle size and decide whether to keep antd. If you do not like it, plan B is the project's own components with Tailwind (previous plan).

### Phase 2: migrate screens (one per task, no behavior change)
- **A3 (M) AI settings:** `Form`, provider `Select`, `Input.Password`, model `Select` with search and `optionRender` (replaces `ModelPicker`), "free only" `Checkbox`, `Alert` for privacy and the key notice, buttons.
- **A4 (M) Tailor to a job:** `Steps` for the steps, `Select`, `Input.TextArea` with a counter, priority `Tag`, `Alert`, coverage `Table`, `Collapse` for the before/after.
- **A5 (M) `CVForm`, personal data, objective and skills** with `FormField`.
- **A6 (M) `CVForm`, lists** with `RepeatableItem` and `AddItemButton`. Target: `CVForm` with less than half of the 570 lines.
- **A7 (M) The rest:** `Sidebar` with `Menu` or `List` (fixes the button inside a button), `BackupMenu` with `Dropdown`, `RestoreBackupModal` and confirmations with antd's `Modal`, `Notice` → `message`, `LanguageSelector` with `Segmented`, document title. Remove the project's own `Modal.tsx` and `Notice.tsx`.

**Checkpoint 2:** full flow in the browser (edit, switch resumes, PDF, backup, AI settings, tailor to a job), including keyboard only; before and after screenshots.

### Phase 3: maintain
- **A8 (XS) Lint and documentation.** `no-restricted-syntax` rule; `docs/components.md` and `docs/dependencies.md` updated.

**Final checkpoint:** tests, lint, build, Definition of Done; you review and decide on the commit (`/commit`).

## Git

- A change separate from the AI one. After you run `/commit` on the current changes (local proxy, model list, key notices), create `refactor/antd-components` from `feature/ai-job-tailoring` and open its own PR, stacked like #7.
- No commit without `/commit`.

## Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Tailwind and antd fighting over styles | High | CSS layers in A1, tested before migrating any screen. |
| RHF losing values or the autosave | High | `FormField` with `Controller` tested in A2 before `CVForm`. |
| Much bigger bundle | Medium | Measured in A1; you decide at checkpoint 1. |
| Look very different from today's | Medium | Theme with the current colors; screenshots at checkpoint 1. |
| Losing accessibility work already done (modal focus, `role=status` regions) | Medium | Check with keyboard and screen reader at checkpoint 2; antd covers focus and Escape in `Modal`, and `message` uses a live region. |

## Open questions

- Is it ok to replace the current look with antd's (with the app's colors), or do you want antd as "hidden" as possible?
