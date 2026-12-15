---
name: git-worktree
description: Project rule for git worktrees - always create them inside .claude/worktrees/ in this repo, never next to the project or in /tmp. Use whenever creating, moving, using or removing a git worktree here, including temporary ones to check commits or to work on another branch without changing the user's checkout.
---

# Git worktrees go in `.claude/worktrees/`

Every worktree of this project lives in **`.claude/worktrees/<name>`**, inside the repository folder. Never in `../`, `/tmp` or the scratchpad.

- `.claude/` is in `.gitignore`, so worktrees never show up in `git status`.
- ESLint (`globalIgnores` in `eslint.config.js`), Vitest (`test.exclude` in `vite.config.ts`) and the Vite dev server (`server.watch.ignored`) ignore `.claude/`. Without that, `npm test` and `npm run lint` in the main folder also run on every worktree's copy of `src/`. Keep these ignores if those files change.

## Why use one

The user keeps their main folder on the branch they are testing. When the work belongs to another branch, use a worktree instead of `git switch` / `git checkout` in the main folder, unless the user asks to switch.

## Name

The branch name with `/` replaced by `-`: `feature/pdf-import` → `.claude/worktrees/feature-pdf-import`. Temporary worktrees for checks: `.claude/worktrees/tmp-<purpose>`, e.g. `tmp-commit-check`.

## Create

```bash
git fetch origin
git worktree add .claude/worktrees/fix-resume-adjustments -b fix/resume-adjustments origin/main   # new branch
git worktree add .claude/worktrees/feature-pdf-import feature/pdf-import                           # existing branch
```

New branches start from `origin/main` unless the user says otherwise. Do not stack a branch on another open PR's branch without asking.

Always pass `--no-track` when the start point is a remote branch (`git worktree add <path> -b <branch> --no-track origin/main`). Without it the new branch tracks `origin/main`, and a plain push or VS Code's "Sync Changes" (no confirmation here) sends its commits straight to `main`. This happened on 2026-11-18 with `refactor/pdf-description`. Set the real upstream on the first push with `git push -u origin <branch>`.

## Dependencies

- Run `npm ci --no-audit --no-fund` inside the worktree when its `package.json` differs from the main folder's, or when it will run the app or the build.
- A symlink to the main folder's `node_modules` is only safe for a quick check on the same dependencies (e.g. checking commits of the current branch). It breaks as soon as the branches have different packages.

## Run commands in it

Use `git -C <path>` and `cd <path> && ...` in the same command; the shell returns to the main folder afterwards. For the dev server use a free port (`npx vite --port 4319 --strictPort`) so it does not clash with the user's server, and stop it when done.

## Move changes between folders

- Uncommitted changes: `git diff > <scratchpad>/x.patch` in one folder, `git apply <scratchpad>/x.patch` in the other, then `git checkout -- <files>` where they no longer belong.
- A branch can be checked out in only one folder. To open it in the main folder, save its uncommitted changes as a patch, `git worktree remove --force <path>`, then `git switch <branch>` and apply the patch.

## Remove

```bash
git worktree remove .claude/worktrees/<name>           # refuses if there are uncommitted changes
git worktree remove --force .claude/worktrees/<name>   # only after saving or discarding them on purpose
git worktree prune
```

Remove temporary worktrees as soon as the check ends. Before removing one with uncommitted changes, tell the user what would be lost.

## Never

- Create a worktree outside `.claude/worktrees/`.
- Commit or push from a worktree without the user's authorization (same rule as `/commit`).
- Touch worktrees that other tools made elsewhere (e.g. `~/.local/share/...`).
