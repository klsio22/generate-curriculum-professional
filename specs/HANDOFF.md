# Handoff

Baton pass between sessions and agents. Read it before starting and record here the end of every task.

Updated on 2026-12-19.

## Now

- `main` has all the features of the plans marked as done in [README.md](README.md). The last one was the ATS check ([#15](https://github.com/klsio22/generate-curriculum-professional/pull/15)), followed by the AI usage record ([#16](https://github.com/klsio22/generate-curriculum-professional/pull/16)) and the CI ([#17](https://github.com/klsio22/generate-curriculum-professional/pull/17)).
- The repository polish went in through [#18](https://github.com/klsio22/generate-curriculum-professional/pull/18). CI passed on `main`.
- The `docs/specs-folders` PR (numbered spec folders, English documentation) is open for review.
- The pending items are gathered in [spec 008](008-pending-items/spec.md). Its documentation part is done on this branch; P3 and P4 (app changes) go to a new branch after the merge. Spec 007 was not done, by the author's decision.

## Tasks

### Documentation in English (`docs/specs-folders`): DONE (waiting for review in the PR)

- **Done:** specs 001 to 008, [README.md](README.md) and this handoff translated into English (P6 of spec 008). The Portuguese named files in `docs/` were renamed (`architecture.md`, `components.md`, `dependencies.md`, `ai-job-tailoring.md`, `pdf-import.md`, `ai-usage.md`) and the links in the README, docs, specs and the `no-code-comments` skill were fixed (P7). `docs/ai-usage.md` was translated, and the docs index gained the PDF import page. The `open-pr` skill now writes PR descriptions in English (P8). While translating, the finished tasks T0 to T9 of 001 were checked off, the 005 item in 004's `todo.md` was closed and the title of 006 was fixed (part of P2). Spec 007 got a "Why it was not done" section.
- **Decided by the author:** all project documentation is in English; plans are drafted in Portuguese for review and switched to English when execution starts. Spec 007 is kept as a record, not deleted.
- **Verified:** no relative link in `specs/`, `docs/` or the README points to a missing file; no reference to the old doc names is left.
- **Language skills:** new project skill `.claude/skills/english-only` (docs, specs, commits and PRs in English) and a global skill `pr-in-english` in `~/.claude/skills` (linked in `~/.copilot/skills`), so PRs are in English in every repository.
- **Left:** the rest of P2 (review checkpoints in 001's and 002's `todo.md`, which need the author's confirmation), P3 and P4 on a new branch, and P5 (author's test with a real key).

### Spec 008 and spec review (`docs/specs-folders`): DONE

- **Done:** created [spec 008](008-pending-items/spec.md) with the pending items of specs 001 to 007 and the translation of the documentation into English. Spec [007](007-architecture-layers/spec.md) was marked as not done, because the folder structure had already been reorganized. The title of [005](005-code-structure/spec.md) lost its "Plano (futuro):" prefix. The index ([README.md](README.md)) was updated.

### Numbered spec folders (`docs/specs-folders`): DONE (waiting for review in the PR)

- **Done:** the 7 loose specs in `specs/` were moved with `git mv` to `001-ai-job-tailoring` through `007-architecture-layers`, each with a `spec.md` (the old `*-plan.md`) and, when there was one, a `todo.md`. Each `spec.md` got the `Status:` line that the global session start hook reads. Internal paths and the index ([README.md](README.md)) were fixed. This handoff got the "Now" section. The project skill `.claude/skills/planning-and-task-breakdown` now writes to `specs/NNN-topic/spec.md` and `todo.md`, so files do not get scattered again.
- **Verified:** no broken relative link inside `specs/`; `~/.claude/skills/spec/scripts/status.sh` lists the 7 specs; lint and tests.
- **Left:** the author reviews and merges the `docs/specs-folders` PR.

### Repository polish (`chore/repo-polish`): DONE

- **Done:**
  - README: clone with the real URL (`klsio22/generate-curriculum-professional`) and a link to the new [LICENSE](../LICENSE) file (MIT, 2024, Klesio).
  - README: "Screenshots" section with 4 screenshots in `docs/images/` (editor in Portuguese and in English, sidebar and ATS analysis), taken at 1440x900 with the app's sample data.
  - Dependencies: `i18next` 25 to 27 and `react-i18next` 16 to 18, plus `npm audit fix` (`cross-spawn` and `minimatch`). `npm audit` ended with 0 vulnerabilities. The major version required two changes: `t(..., issue.params ?? {})` in `AtsDrawer.tsx` (the new types do not accept `undefined`) and removing `showSupportNotice` in `readBack.tsx` (option removed in v26).
  - GitHub: repository description and topics filled in.
- **Verified:** `tsc -b`, lint, 200 tests in 22 files and build. In the app (`vite preview`), PT/EN language switching and the ATS analysis working.
- **Screenshots:** the originals and the capture script (headless Chrome through the debugging protocol, nothing installed) are in `.tmp/screenshots/`, which git ignores.
- **Merge:** went into `main` through [#18](https://github.com/klsio22/generate-curriculum-professional/pull/18).

### CI with GitHub Actions: DONE

- **Done:** `.github/workflows/ci.yml` runs `npm ci`, `tsc -b`, lint, tests and build on every PR and on push to `main`, with read-only permissions and actions pinned by SHA. The Node version comes from `.nvmrc` (26). The README got the badge and the "Continuous integration" section.
- **Branch:** on 2026-12-18 `main` (after #16) was merged into `ci/github-actions`, without conflicts.
- **Verified:** locally on the updated branch, with Node 26.13.1, `npm ci`, `tsc -b`, lint, 200 tests in 22 files and build passed.
- **Push:** the `gh` token does not have the `workflow` scope, which GitHub requires for files in `.github/workflows/` pushed over HTTPS. The branch was pushed over SSH (`git@github.com:klsio22/generate-cv.git`), without changing the `origin` remote.
- **Merge:** went into `main` through [#17](https://github.com/klsio22/generate-curriculum-professional/pull/17).

### AI usage record and versioned specs: DONE

- **Done:** `specs/`, `.claude/skills/` and `.claude/references/` are now versioned, while `.claude/worktrees/` and `.claude/settings.local.json` stay ignored. Created [README.md](README.md) (index with status), this handoff and [docs/ai-usage.md](../docs/ai-usage.md).
- **Merge:** went into `main` through [#16](https://github.com/klsio22/generate-curriculum-professional/pull/16).

## Next steps

Items left over from the finished plans:

- [ ] The rest of [spec 008](008-pending-items/spec.md): P2 (author's confirmation), P3 and P4 (new branch), P5 (author's test).
- [ ] Repository standards: `CONTRIBUTING.md`, PR and issue templates, Dependabot and test coverage in CI.
