---
name: english-only
description: Language rule for this project. All documentation (docs/, specs/, specs/HANDOFF.md, READMEs), commit messages and pull requests are in English; plans are drafted in Portuguese for the author's review and switched to English when execution starts. Use whenever writing or editing a doc, spec, todo, handoff entry, README, commit message or PR text in this project.
---

# English only (this project)

Talk to the user in Brazilian Portuguese (pt-BR). What goes into the repository is in English.

## What is in English

| Where | Rule |
|---|---|
| `docs/`, `README.md`, `docs/README.md` | English, file names included (`architecture.md`, not `arquitetura.md`) |
| `specs/README.md`, `specs/HANDOFF.md` | English |
| `specs/NNN-topic/spec.md` and `todo.md` | English once execution starts (see "Plans" below) |
| Commit messages | English, conventional commits (skill `commit`) |
| Pull requests | English: title, description, comments, review replies (global skill `pr-in-english`, project skill `open-pr`) |
| Code and identifiers | English, as already done; no comments (skill `no-code-comments`) |

## Plans

1. A new spec is drafted in **Portuguese**, so the author can review it.
2. When the author approves and execution starts, switch the spec file to **English** in the same branch, before or together with the first task.
3. Record in `specs/HANDOFF.md` (in English) what was done.

## What stays as it is

- App texts in Portuguese (the `pt-BR` locale, UI labels, sample resume data) are content, not documentation.
- Quotes of UI labels or of the author keep their language, with the English meaning next to them when it helps: "Adaptar para vaga" ("Tailor to a job").
- Older PRs (up to #18) were written in Portuguese and are not edited.

## Before finishing

- `grep` the changed `.md` files for Portuguese words (`não`, `são`, `currículo`, `tarefa`) to catch leftovers.
- No em dash or en dash (global skill `no-dash`).
- Relative links still point to existing files.
