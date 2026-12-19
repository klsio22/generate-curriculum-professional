# Functions that build JSX inside components

Status: OK, done in commits straight to `main` (`1f0f64a`, `cb8a043`, `a1e8b8f`).

Noted on 2026-11-18, at the user's request, to look at later. Nothing had been changed at that point.

## Context

Some components define, inside their own body, functions that build JSX (`renderDescription`, `field`, `itemGrid`...). They work, but:

- they are recreated on every render and do not show up as components in React DevTools;
- they mix rules (parsing text, choosing fields) with drawing, and the rule is only tested indirectly;
- they grow with the component (`CVDocument.tsx` has 294 lines, `TailorJobModal.tsx` 400).

## Where it happens

| File | Function | What to do |
|---|---|---|
| `src/features/pdf/CVDocument.tsx` (`renderDescription`, called 3 times) | Parses the text (a line ending in `:` becomes a subheading, the following ones become items) and draws it | **Priority.** Split into a pure `parseDescription(text)` (in `textUtils.ts`, with tests) that returns `{ kind: 'subheading' \| 'item' \| 'paragraph', text }` blocks, and a module level `<Description text />` component |
| `src/features/cv-editor/CVForm.tsx` (`field`, `itemGrid`) | They only pass on `control`, `t` and `onSave` | Turn them into components (`<SpecField>`, `<ItemGrid>`) that get these values as props |
| `src/features/backup/BackupMenu.tsx` (`itemLabel`) | Uses nothing from the component | Move it out of the component |
| `TranslateModal.tsx` (`renderFooter`), `TailorJobModal.tsx` (`footers`), `ModelCombobox.tsx` (`emptyContent`) | Depend on the component's state | Acceptable as they are; revisit only if the components grow |

Not counted: `menuItemsFor` (Sidebar) and `columns` (TailorResultView) are configuration in the format antd asks for.

## Finding in `renderDescription`

The "item inside a subheading" and "paragraph" branches use the same style (`styles.bulletItem`). The indentation that `docs/components.md` describes ("lines after it are indented items") does not happen in the PDF, and the `isInsideSubheading` state changes nothing visually. In the refactor, decide with the user: create an indented item style (with a bullet?) or simplify the rule and the documentation.

## Tasks (suggested branch: `refactor/pdf-description`)

- [x] **R1 (S)** Pure `parseDescription` + tests (subheading, items up to the blank line, paragraphs, blank lines, spaces).
- [x] **R2 (S)** `<Description>` in `CVDocument`, using `parseDescription`; decide the indented item style. Verif.: the PDF round trip test (`roundTrip.test.tsx`) keeps passing; compare the PDF before and after.
- [x] **R3 (S)** `CVForm`: `field` and `itemGrid` as components. Verif.: same form in a screenshot; saving on field blur keeps working.
- [x] **R4 (XS)** `BackupMenu`: `itemLabel` outside the component.
- [x] Docs: `docs/components.md` (CVDocument and CVForm).
