# ATS check

Status: OK, done in [#15](https://github.com/klsio22/generate-curriculum-professional/pull/15).

Branch: `feature/ats-check` (created on 2026-11-18 from main, worktree `.claude/worktrees/feature-ats-check`). Reuses `extractPdf` and `parseResume`.

## Context

Tools such as Jobscan and Resume Worded simulate an ATS: they extract the text from the PDF, compare keywords with the job and check the formatting. None of them tests a real ATS (Gupy, Workday, Greenhouse), and each one reads differently. The score is always heuristic; the screen should say so.

## Proposal

1. **Round trip:** generate the PDF of the open resume, extract the text and read it with the same reader as the import; compare with the form data and show what a machine reads:
   - name, email, phone and links found;
   - sections recognized by their titles;
   - readable dates in each experience and education entry;
   - accents and characters extracted correctly (font/encoding);
   - reading order.
2. **Job keywords:** paste the job posting and see the coverage (`keywords.ts`). Keyword extraction with AI (already exists) or a list typed by the user.
3. **Simple checks:** number of pages, empty sections, items without a date, PDF metadata, file name.

## Open

- Where the screen goes: a button in the header or an extra step in "Tailor to a job".
- Whether the score is a number or just a list of ok / attention items.


## Phase 1 (request from 2026-11-18): sample template ready for ATS

User's goal: the sample resume (`defaultCV.ts`) should pass "100% of ATSs".

There is no official ATS score: each system (Gupy, Workday, Greenhouse...) reads differently and keyword scoring depends on the job. What can be guaranteed and measured is **100% of a list of reading requirements**, checked by an automated test (generate the PDF, extract the text, read it with `parseResume` and compare field by field).

### Diagnosis of the current PDF (pdftotext/pdffonts on the template)

Already meets: one column, real selectable text, correct reading order, standard section titles, no tables or images with text, standard fonts (Helvetica) with accents extracted correctly, metadata (Title, Author, Keywords).

Problems in the sample content:

| # | Problem | Proposed fix |
|---|---|---|
| A1 | Links come out as "usuario-linkedin", "usuario", "meu-portfolio": whoever reads only the text loses the address | Display name = short address (`linkedin.com/in/catarina-dantas`, `github.com/catarinadantas`, `catarinadantas.dev`) |
| A2 | Empty address: ATSs filter by city | `São José dos Campos, SP` |
| A3 | Dates in the future (2026 to 2038): impossible length of experience | Past and consistent dates (education 2014 to 2020, experience 2018 to present) |
| A4 | Mixed date formats ("Maio de 2030" and "Jan 2034") | One format only: `Mai 2020` |
| A5 | Phone outside the Brazilian pattern ("(12) 456-7890") | `(12) 98765-4321` |
| A6 | Education topics in English in a pt-BR resume | Translate |
| A7 | Generic skills, without the technologies mentioned in the profile (C#, Java, Ruby) | A list of hard skills consistent with the profile and experiences |
| A8 | Experiences without bullets; interpersonal skills in long first person paragraphs | "Principais resultados:" ("Key results:") subheading + items with • (depends on `refactor/pdf-description`); interpersonal skills as short items |
| A9 | Job title in ALL CAPS in the form | `Desenvolvedora de Software` (the PDF already styles it) |

### Tasks

- [x] **F1** "ATS checklist" test (`atsChecklist.test.tsx`): sample PDF → text → `parseResume`; check complete contact (email, phone, city, readable URLs in the text), recognized sections, readable dates in the past, one date format, no empty fields, no lost characters.
- [x] **F2** Adjust `defaultCV.ts` (A1 to A9) until F1 passes; update `roundTrip.test.tsx` if it depends on the old text.
- [x] **F3** Docs: ATS requirements the template meets, in `docs/`.
- [x] Phase 2: "Analyze for ATS" screen in the AI ▾ menu, list with counts (decided on 2026-11-18), `src/features/ats/`.

### Open

- A8 uses the • items from `refactor/pdf-description`: do Phase 1 after it is merged, or rebase.
- A1 only in the sample, or also change the PDF to always print the link's address (loses the "display name").
