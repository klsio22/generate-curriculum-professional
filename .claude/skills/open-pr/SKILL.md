---
name: open-pr
description: Opens or updates a GitHub pull request for the current branch, with the PR title set to exactly the branch name (e.g. "feature/ai-job-tailoring"). Use when the user asks to open, create, update or rename a PR in this project; never on Claude's own initiative.
argument-hint: "[base branch] [optional note about the PR]"
---

# Open a pull request

Run only when the user asks for a PR in the current message. Opening or editing a PR is public: the asked-for PR only, nothing else.

## Title = branch name

The PR title is **exactly** the head branch name, with nothing added or changed:

| Branch | PR title |
|---|---|
| `feature/ai-job-tailoring` | `feature/ai-job-tailoring` |
| `refactor/antd-components` | `refactor/antd-components` |

Not a conventional-commit sentence, not translated, not "Feature/ai job tailoring" (GitHub's default for single-commit branches is a prettified sentence, so always pass the title explicitly).

## Steps

1. **Branch.** `BRANCH=$(git branch --show-current)`. If it is `main`, stop: a PR needs a feature branch.
2. **Clean and pushed.** `git status --short` must be empty (if not, tell the user and suggest `/commit`). Push with `git push -u origin "$BRANCH"` if the branch has no upstream or is ahead of it.
3. **Existing PR?** `gh pr list --head "$BRANCH" --state open --json number,title,baseRefName`.
   - If one exists, do not open another. Fix its title if needed (step 6) and update the body only if the user asked.
4. **Base.** `main` by default. If the branch was created from another open PR's branch (it contains commits that are not in `main` and belong to that PR), use that branch as base and say so in the body ("Stacked on #N"). If unclear, ask.
5. **Create:**
   ```bash
   gh pr create --base "$BASE" --head "$BRANCH" --title "$BRANCH" --body-file "$BODY_FILE"
   ```
   Write the body to a file in the scratchpad, not inline.
6. **Edit the title of an existing PR.** `gh pr edit` fails in this repo (Projects classic deprecation in GraphQL), so use the REST API:
   ```bash
   gh api -X PATCH repos/{owner}/{repo}/pulls/<number> -f title="$BRANCH" --jq '.number,.title'
   ```
7. **Report** the PR number, link, title and base.

## Body

The language rule comes from the global skill `pr-in-english` and the project skill `english-only`.

In English, like all project documentation (PRs up to #18 were written in Portuguese; leave them as they are). Build it from `git log main..HEAD` and `git diff main...HEAD --stat` (against the base from step 4):

```markdown
> Stacked on #N (`<base branch>`). After #N is merged into `main`, the base of this PR moves to `main`.   ← only for stacked PRs

## Summary

What changes for the user and why, in a few sentences.

## What changes

- Grouped by area (a table when there are many parts), naming the main files or components.

## How it was tested

- `tsc`, lint, tests and build (say which ones ran and passed).
- What was checked in the browser, if anything.
```

Only facts that are in the commits. No checklist of things that were not done.

## Never

- Open a PR the user did not ask for, or open a second PR for a branch that already has one.
- Change the title to anything other than the branch name.
- Push with `--force`, or merge or close PRs, unless the user asks explicitly.
