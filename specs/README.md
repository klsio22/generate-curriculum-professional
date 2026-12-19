# Specs

Plans written before each feature, with the tasks checked off as they were done. Each plan became a branch and a pull request. Since these documents guide the work with AI, they are explained in [docs/ai-usage.md](../docs/ai-usage.md).

Before continuing any work, read [HANDOFF.md](HANDOFF.md), which records where the last task stopped.

## Index

| Spec | Topic | Tasks | Status | Pull request |
|---|---|---|---|---|
| [001](001-ai-job-tailoring/spec.md) | Tailor a resume to a job with AI (BYOK, no back-end) | [todo.md](001-ai-job-tailoring/todo.md) | Done | [#7](https://github.com/klsio22/generate-curriculum-professional/pull/7) (stacked on [#6](https://github.com/klsio22/generate-curriculum-professional/pull/6)) |
| [002](002-antd-components/spec.md) | Components with Ant Design | [todo.md](002-antd-components/todo.md) | Done | [#8](https://github.com/klsio22/generate-curriculum-professional/pull/8) |
| [003](003-pdf-import/spec.md) | Import a resume from PDF | [todo.md](003-pdf-import/todo.md) | Done | [#10](https://github.com/klsio22/generate-curriculum-professional/pull/10) |
| [004](004-ai-refine/spec.md) | Translation, history and an AI adjustment chat | [todo.md](004-ai-refine/todo.md) | Done, with 2 items for the future | [#12](https://github.com/klsio22/generate-curriculum-professional/pull/12), [#13](https://github.com/klsio22/generate-curriculum-professional/pull/13), [#14](https://github.com/klsio22/generate-curriculum-professional/pull/14) |
| [005](005-code-structure/spec.md) | Functions that build JSX inside components | in the spec | Done | commits straight to `main` (`1f0f64a`, `cb8a043`, `a1e8b8f`) |
| [006](006-ats-check/spec.md) | ATS check | in the spec | Done | [#15](https://github.com/klsio22/generate-curriculum-professional/pull/15) |
| [007](007-architecture-layers/spec.md) | Organization by layers (light version) | in the spec | Not done (not needed now) | |
| [008](008-pending-items/spec.md) | Pending items from the finished plans and English documentation | in the spec | In progress (documentation done) | `docs/specs-folders` |

Organization work without its own spec, recorded only in [HANDOFF.md](HANDOFF.md):

| Topic | Status | Pull request |
|---|---|---|
| AI usage record and versioned specs | Done | [#16](https://github.com/klsio22/generate-curriculum-professional/pull/16) |
| CI with GitHub Actions | Done | [#17](https://github.com/klsio22/generate-curriculum-professional/pull/17) |
| Repository polish (README, license, screenshots, dependencies) | Done | [#18](https://github.com/klsio22/generate-curriculum-professional/pull/18) |
| Numbered spec folders and English documentation | In review | `docs/specs-folders` |

Items left open inside finished plans are listed in [HANDOFF.md](HANDOFF.md), in the "Next steps" section.

## How a spec is used

Each spec lives in its own folder, `specs/NNN-topic/`, with a 3 digit number in the order it was created. Only this index and [HANDOFF.md](HANDOFF.md) sit at the root of `specs/`.

1. **Spec** (`NNN-topic/spec.md`): `Status:` line, context, decisions made with the author, risks and what is out of scope. It is drafted in Portuguese for the author's review and switched to English when execution starts.
2. **Tasks** (`NNN-topic/todo.md` or a section of the spec): each task has a size (XS to M), an acceptance criterion and how to verify it (`tsc -b`, lint, tests, build).
3. **Branch and PR**: one branch per plan, with the PR title equal to the branch name.
4. **Record**: tasks are checked `[x]` as the commits go in, and [HANDOFF.md](HANDOFF.md) says where the work stopped.

The old specs had loose names (`plan.md`, `componentes-plan.md` and others) and were moved to the numbered folders on 2026-12-18. The specs and docs were translated into English on 2026-12-19, when the files in `docs/` also got English names. Old PRs on GitHub still mention the previous paths and are written in Portuguese.
