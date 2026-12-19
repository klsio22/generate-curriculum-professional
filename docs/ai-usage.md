# Use of AI in development

This project was built with the help of AI coding assistants. This document records how they were used, which rules they followed and where human review happens. The goal is to make the process transparent for anyone who evaluates the code.

> Not to be confused with the "Tailor to a job" feature, in which the **app's user** uses an AI with their own key. That feature is described in [ai-job-tailoring.md](ai-job-tailoring.md).

## Tools

| Tool | Use |
|---|---|
| Claude Code (Anthropic) | Planning the specs, implementation, tests, code review and documentation |
| Cursor | Assisted editing in the editor |

## Workflow

Every feature went through the same steps:

1. **Spec before code.** The author describes what they want and the AI writes a plan in [`specs/`](../specs/README.md): context, decisions, risks and small tasks with acceptance criteria. Product decisions are recorded as "decided with the user".
2. **Plan review.** The author approves, corrects or cuts the plan before any code is written.
3. **Implementation in its own branch.** One branch per plan. When the branch is not the one open in the editor, the work goes to a worktree in `.claude/worktrees/`, so the main folder is not touched.
4. **Verification on every task.** `tsc -b`, `npm run lint`, `npm test` and `npm run build`, plus SonarQube on the changed files. Screen flows are checked in the browser.
5. **Commits and PR.** Conventional commits, one per topic, and a pull request describing what changes and how it was tested. The author reviews and merges. The [CI](../.github/workflows/ci.yml) runs the same checks on every PR.
6. **Record.** Tasks are checked off in the specs, and [`specs/HANDOFF.md`](../specs/HANDOFF.md) says where the work stopped, so the next session can continue without losing context.

## Project rules for the AI

The rules are versioned in [`.claude/skills/`](../.claude/skills/), as instructions the assistant loads when a task calls for them:

| Skill | What it ensures |
|---|---|
| `planning-and-task-breakdown` | Plans split into small, ordered and verifiable tasks |
| `no-code-comments` | Code without comments: names and structure explain the intent |
| `sonar-check` | No SonarQube issues in the changed files |
| `git-worktree` | Worktrees only inside `.claude/worktrees/`, without mixing branches |
| `commit` | Commits split by topic, only when the author asks |
| `open-pr` | PR title equal to the branch name, and a description with the tests that were run |
| `english-only` | Docs, specs, commits and PRs in English; plans drafted in Portuguese for review, then switched to English |

The [definition of done](../.claude/references/definition-of-done.md) applies to every change: acceptance criteria met, tests passing, clean lint and updated docs.

## Human review and authorship

- No change goes in without the author's approval: the plan is approved first, and the author does the merge.
- Commits carry only the author's identity, with no AI co-authorship. The author is responsible for the code.
- The AI does not merge, does not force push and does not publish anything without an explicit request.

## Limits and precautions

- **Generated code can be wrong.** That is why every task has automated tests and acceptance criteria, and the CI blocks what does not pass.
- **Security.** The code follows OWASP (Top 10 and LLM Top 10). For example, the user's API key stays only in the browser and is never logged, and the CI runs with read-only permissions.
- **Personal data.** No real resume was used in the tests. The sample resume is fictional.
