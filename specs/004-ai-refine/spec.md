# Plan: translation, history and an AI adjustment chat

Status: OK, done in [#12](https://github.com/klsio22/generate-curriculum-professional/pull/12), [#13](https://github.com/klsio22/generate-curriculum-professional/pull/13) and [#14](https://github.com/klsio22/generate-curriculum-professional/pull/14), with 2 items for the future in [todo.md](todo.md).

Tasks: [todo.md](todo.md). Starts from `main` after #11 (`fix/resume-adjustments`) was merged.

## Overview

Three user requests about the "Tailor to a job" flow:

1. **Translate** a resume PT ↔ EN, on demand or automatically when the job posting is in another language.
2. **History** of what the AI generated: what changed, for which job, with which model, and the option to go back to a version.
3. **Chat** to ask for small adjustments ("make the summary shorter") and to state new facts ("I have this requirement, I studied it recently"), without breaking the no-invention rule.

The order is this one: the chat depends on the history (to undo) and on the language guards (to avoid mixing languages).

## What exists today (and the two problems found)

- "Tailor to a job" already has an **output language** (Automatic = the job's language, Portuguese, English). "Automatic" translation already partly exists.
- **Problem 1: half translation.** `mergeTailoredCV` (`parse.ts`) always copies from the base resume: job titles, courses, institutions, languages, dates and project names. So tailoring a PT resume to an EN job produces a mixed resume: summary and descriptions in English, but "Desenvolvedora de Software", "Ciência da Computação", "Inglês (Avançado)" and "Atual" in Portuguese. The education topics too: `mergeEducation` only accepts topics identical to the original ones, so the translated ones are dropped and the Portuguese ones come back.
- **Problem 2: PDF titles follow the interface, not the resume.** `CVDocument` and `pdfMetadata` use `i18n.language`. A resume in English downloaded with the app in Portuguese comes out with "Experiência Profissional", "Formação Acadêmica" and `pt-BR` metadata.
- There is no history: the tailoring result (analysis, coverage, changes, missing keywords) is shown once and is lost on save; only `meta.targetJob`, `company`, `keywords` and `sourceCvId` remain.
- There is no chat. The client (`chatJSON`) already takes a list of messages, and the anti-invention guards of `mergeTailoredCV` can be reused.

## Architecture decisions

- **Language per resume.** New field `language?: 'pt-BR' | 'en'` in `CVData`. The PDF (titles, labels, metadata) uses the resume's language; without the field, it uses the interface language (compatible with old resumes and backups).
- **Translation creates a new resume**, like tailoring: the original never changes. Its own prompt, which also translates job titles, courses, languages and spelled out dates, and keeps proper names (companies, institutions, technologies, projects). Guards in code: same ids and number of items; company, institution and contact copied from the original.
- **Tailoring to another language = translate + tailor.** When the output language differs from the base resume's language, tailoring follows the same rules as translation, so it does not come out mixed.
- **History stored separately** (`localStorage`, key `cv-history`, by resume id), so the resume stays light. It keeps only AI events: tailoring, translation, chat adjustment and restore. Manual edits do not become versions, because the autosave on every field would fill the history. Limit of 20 entries per resume. The backup now includes the history (new format version, still accepting old backups).
- **Each history entry** stores: date, type, model, the content before and after (only the parts the AI can change), the list of changes and, for tailoring, the job, the analysis, the coverage and the missing keywords.
- **The chat returns a proposal, it does not change things directly.** JSON response: `{ reply, patch, declaredFacts }`. The `patch` has the same format as tailoring and goes through the same guards. The user sees the proposal as a before/after by section and picks "Apply" or "Discard". Applying creates a history entry, so it can be undone.
- **Declared facts.** When the user states something new ("I learned GraphQL in a course in 2026"), the fact is saved in the resume (`meta.declaredFacts`) and goes into the prompt as user data. The AI may use the resume and these facts, and nothing else. The screen shows what came from a declared fact and offers to add it to the base resume too.
- **Privacy:** the chat sends the same as tailoring (`resumeForPrompt`, without contact data) plus the user's messages.

## Slices and branches

| Branch | Tasks | Delivers |
|---|---|---|
| `feature/resume-translation` | T1 to T3 | Language per resume, translate PT ↔ EN, tailoring without mixed languages |
| `feature/ai-history` | T4 and T5 | History of tailoring and translations, with version restore |
| `feature/ai-refine-chat` | T6 to T8 | Adjustment chat with declared facts and the "I have this" shortcut |

## Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| A small model translates proper names ("Universidade Federal" → "Federal University") | Medium | Company and institution copied from the original in code; prompt with examples |
| Full `localStorage` (job posting of up to 15 thousand characters per entry) | Medium | Limit of 20 entries per resume, store only the editable parts, clear notice when the browser limit is exceeded |
| Chat used to invent experience | High | Only the `patch` is applied, through the `mergeTailoredCV` guards; new facts are visible and flagged in the review |
| Token cost with long conversations | Low | Send only the latest messages and the current resume, not the whole history |

## User decisions (2026-11-18)

All recommendations accepted:

1. Translating always creates a copy.
2. A fact declared in the chat: also offer to add it to the base resume, with confirmation.
3. History only of AI events.
4. The chat opens from "Tailor to a job" (the AI flow), for any resume; with a linked job, it uses the job as context.

Step by step execution: one branch at a time, with the PR opened at the end of each one, before starting the next. #11 has been merged; `feature/resume-translation` starts from `main`.
