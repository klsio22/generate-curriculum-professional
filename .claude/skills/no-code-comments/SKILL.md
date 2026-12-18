---
name: no-code-comments
description: Project rule that source code has no comments (no JSDoc on props, types or functions, no inline `//` notes, no JSX `{/* */}` section labels). Use whenever writing, editing or reviewing code in this project (.ts, .tsx, .js, .css), and when asked to clean comments out of the code.
---

# No comments in the code

Source files in this project have **no comments**. Names and structure say what the code does; anything that is not obvious goes in `docs/`, not in the file.

## Not allowed

- JSDoc or block comments on props, fields, types, constants, functions or components:
  ```tsx
  type Props = {
    /** Called when the PDF could not be built. */   // ✗
    onError: (error: unknown) => void;
  };
  ```
- Inline `//` comments that narrate or justify a line (`// Cancel the rename`, `// ignore`, `// not JSON`).
- Trailing comments on values (`'#4f46e5', // indigo-600`).
- JSX section labels (`{/* Header */}`, `{/* Preview Column */}`).
- CSS comments in `src/styles/`.
- Commented-out code.

## Allowed (tool directives only)

- `// eslint-disable-next-line <rule>` and other ESLint directives, with no extra explanation line.
- `// @ts-expect-error` (prefer fixing the type).
- Text that is data, not a comment: e.g. the `//` hints inside the prompt template strings in `src/features/ai/prompts.ts` are sent to the model.

## Where the explanation goes instead

1. **Make the code say it.** Rename the prop, variable or function, extract a well-named helper, or use a clearer type. This removes almost every comment.
2. **Most comments are simply deleted.** A comment that repeats the name (`onError` → "Called when the PDF could not be built") adds nothing.
3. **Non-obvious behavior or a real "why"** (a workaround, a provider quirk, a rule the user sees) goes in the matching file in `docs/`:
   - `docs/componentes.md`: components, hooks, UI rules (antd, focus, PDF preview and layout)
   - `docs/arquitetura.md`: folder structure, data flow, persistence
   - `docs/dependencias.md`: libraries and build setup (`vite.config.ts`)
   - `docs/ia-adaptacao-vaga.md`: AI providers, prompts, parsing and its guards
   - `docs/import-export-json.md`: backup format and restore
   Before adding, check the doc already covers it; usually it does.
4. **Behavior that must not regress** is better kept as a test than as prose.

## Notes

- An empty `catch {}` is fine: ESLint is configured with `no-empty: allowEmptyCatch`, so no placeholder comment is needed.
- When editing a file that still has comments, remove them as part of the change.
- Quick check for leftovers:
  ```bash
  grep -rnE '(^|\s)(//|/\*)|\{/\*' src eslint.config.js vite.config.ts | grep -vE 'eslint-(disable|enable)|prompts\.ts'
  ```
