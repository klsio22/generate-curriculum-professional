---
name: sonar-check
description: Keeps code free of SonarQube issues (the rules the user's VS Code shows as sonarqube(typescript:Sxxxx)). Use while writing or editing .ts/.tsx in this project - check each edited file before saying it is done - and when asked to review existing code or a branch for Sonar warnings, bad patterns or code smells.
argument-hint: "[files or 'branch' to review everything changed from main]"
---

# Sonar check

The user runs **SonarQube for IDE** in VS Code. Its findings appear in the Problems panel as `sonarqube(typescript:S…)`. Code is not done while a file Claude touched has one of those.

## Two sources

1. **The user's IDE** (`mcp__claude-vscode__getDiagnostics`, load it with ToolSearch first). Shows exactly what the user sees.
   - Call it with `uri: "file:///<absolute path>"` for each file edited.
   - Keep only diagnostics whose `source` is `sonarqube` (also `eslint` and `ts`). Ignore `cSpell`: unaccented Portuguese words in matching lists (`formacao`, `competencias`) are intentional.
   - The extension analyzes **open files only**. An empty list for a file the user has not opened means "not analyzed", not "clean".
2. **Local SonarJS run** (`eslint-plugin-sonarjs`), for files that are not open and for full reviews. Install it in the scratchpad, never in the project's `package.json` unless the user asks:

   ```bash
   S=<scratchpad>/sonar
   mkdir -p $S && cd $S && npm init -y >/dev/null && npm i --no-audit --no-fund eslint@9 eslint-plugin-sonarjs typescript-eslint typescript
   cat > $S/eslint.config.mjs <<'EOF'
   import sonarjs from 'eslint-plugin-sonarjs';
   import tseslint from 'typescript-eslint';
   export default [{
     files: ['**/*.ts', '**/*.tsx'],
     languageOptions: { parser: tseslint.parser, parserOptions: { projectService: true, tsconfigRootDir: process.env.PROJECT_DIR } },
     plugins: { sonarjs, '@typescript-eslint': tseslint.plugin },
     rules: {
       ...sonarjs.configs.recommended.rules,
       'sonarjs/cognitive-complexity': ['warn', 15],
       '@typescript-eslint/prefer-optional-chain': 'warn',
     },
   }];
   EOF
   cd <project> && PROJECT_DIR=$PWD $S/node_modules/.bin/eslint -c $S/eslint.config.mjs <files>
   ```

   Reuse the install if it is still there. It covers most of the IDE's rules but not all (e.g. `S7755` prefer `.at()`, `S7747` useless spread, `S6819` ARIA roles); check those by hand with the table below.

## While coding

After editing a `.ts`/`.tsx` file, before reporting the task done:

1. Run the IDE diagnostics for the edited files, and the local run for the ones that are not open.
2. Fix every Sonar finding in code Claude wrote or changed. Findings in untouched code: list them for the user, do not fix them unasked.
3. Run `npx tsc -b`, `npm run lint` and the tests again after the fixes.

## Reviewing what is done

When asked to review (a file, a folder, or `branch` = everything changed from `main`):

```bash
git diff --name-only origin/main...HEAD -- '*.ts' '*.tsx'; git diff --name-only -- '*.ts' '*.tsx'
```

Run both sources on those files, then report one line per finding: `file:line`, rule, what to change. Fix only after the user agrees, unless they asked for fixes.

## Rules seen in this project and how to fix them

| Rule | Message | Fix |
|---|---|---|
| S3776 | Cognitive Complexity above 15 | Extract named helpers (a predicate, a per-item function, a lookup table) instead of nested `if`/loops/`switch` |
| S5843 | Regular expression too complex | Replace long alternations with a `Set` of words and a simple tokenizer |
| S8786 / super-linear-regex | Super-linear backtracking | No `\s*x\s*` or `x+$` without an anchor; use `split(',')` + `trim()`, `lastIndexOf`, `indexOf`/`slice`, or anchor both ends with non-overlapping parts |
| S6582 | Prefer optional chain | `a && a.b` → `a?.b` |
| S7755 | Prefer `.at(…)` | `arr[arr.length - 1]` → `arr.at(-1)` (assignments keep the index) |
| S7747 | Useless spread of array literal | `[...['a'], ...['b']]` → `['a', 'b']` |
| S7776 | Should be a `Set` | Fixed lists used with `includes` → `new Set([...])` + `.has()` |
| S3358 | Nested ternary | Small function with early returns, or `if`/`else` |
| S6819 | Use `<output>` instead of `role="status"` | Use the semantic element (`<output>`, `<nav>`, `<button>`...) |
| function-return-type | Function returns different types | Return one type, e.g. always a React node |

## Never

- Silence a rule with `eslint-disable`, `// NOSONAR` or a comment (also see the `no-code-comments` skill).
- Change behavior to please a rule without a test that covers the behavior.
- Add `eslint-plugin-sonarjs` or other tools to the project's dependencies without asking.
