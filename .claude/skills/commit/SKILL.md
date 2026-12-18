---
name: commit
description: Commits the current changes as split commits (one per topic), and pushes only if asked. Run only when the user types /commit or explicitly asks to commit; never on Claude's own initiative.
disable-model-invocation: true
argument-hint: "[push] [optional note about the commit]"
---

# Commit (only when the user authorizes)

The user typing `/commit`, or explicitly asking to commit in the current message, **is** the authorization. Without it, Claude never runs `git commit` or `git push` in this project: it leaves the changes in the working tree and says they are ready to commit.

The authorization covers **the changes present now**. It does not carry over to later changes in the session.

## Strategy: split commits

Always split the work into **one commit per topic** (a feature, a fix, a refactor, docs), never one big commit with everything. Each commit must:

- be about a single topic, with a subject that describes only that topic;
- leave the project working: type check and tests pass at every commit, not only at the last one;
- go in dependency order (shared components and refactors first, then the features that use them, docs last).

When one file has changes from more than one topic (common in `App.tsx` and the `i18n/locales/*.ts` files), stage only the hunks of the current topic: build a patch with the right hunks (`git diff -U1 <file>`, keep the hunks of the topic) and apply it to the index with `git apply --cached`. Interactive `git add -p` is not available.

## Steps

1. **Check the branch.** Run `git branch --show-current`. If it is `main`, stop and ask which branch to create.
2. **Review the changes.** Run `git status --short` and `git diff`. Do not stage files that look unrelated, local or secret (`.env*`, keys, `specs/`, `.claude/`). If unsure, ask. Unstage everything first (`git reset -q`, which keeps the changes) so each commit starts from a clean index.
3. **Plan the split.** Group the changes by topic, order the groups and show the user the plan: one line per commit with its subject and files.
4. **Run the checks on the full working tree** and stop if any fails, showing the error:
   ```bash
   npx tsc -b && npm run lint && npm test && npm run build
   ```
5. **Write each message** in English, conventional-commit style (`feat:`, `fix:`, `chore:`, `docs:`, `test:`, `refactor:`), with an optional scope such as `fix(ai):`. Subject at most 72 characters; the body explains *why*.
6. **Commit each group** with `git add <files>` (named files, not `-A`) or `git apply --cached` for partial files, then `git commit`.
7. **Check every commit**, not only the last: for each new commit, check it out in a temporary worktree in `.claude/worktrees/tmp-commit-check` (see the `git-worktree` skill; `node_modules` linked is fine here, the commits share the branch's dependencies) and run `npx tsc -b` and `npm test`. If one fails, fix the split before pushing. Remove the worktree afterwards.
8. **Push only if** the arguments or the user's message ask for it. Otherwise report and say it was not pushed.
9. **Report** each commit's hash and subject, and whether they were pushed.

## Never

- Commit or push without the user's authorization in the current request.
- Use `--no-verify`, `--amend` on pushed commits, or `push --force` unless the user asks for it explicitly.
- Put unrelated topics in the same commit.
- Open or edit PRs as part of this skill (use the `open-pr` skill when asked separately).
