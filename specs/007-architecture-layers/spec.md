# Plano: organização por camadas (versão leve)

Status: not done, by the author's decision on 2026-12-19: it does not make sense at this point of the project. See "Why it was not done".

Anotado em 2026-11-18, a partir do modelo de arquitetura que o usuário colou (domain / application / infrastructure / presentation, `index.ts` como API pública do módulo). Nada foi mudado ainda.

## O que já existe

- Pastas por funcionalidade (`src/features/<nome>/`), shell em `src/app/`, UI genérica em `src/shared/components/`.
- Regras em funções puras com testes (`refine.ts`, `keywords.ts`, `history.ts`, `parseResume.ts`, `parseDescription`).
- Acesso à IA isolado (`ai/client.ts`, `ai/providers.ts`).

## O que não se aplica (sem back-end)

React Query, DTOs e mappers de API, `use-cases` e `composition.ts` completos, URL como estado.

## Problemas encontrados

- `docs/architecture.md` diz que uma feature não importa de outra, mas há 12 importações cruzadas e um ciclo `ai` ↔ `history`:
  - `ai` → `history/history` (`ResumeContent`, `contentOf`) em `chatHistory`, `RefineChatDrawer`, `TailorJobModal`, `TranslateModal`;
  - `history` → `ai` (`compareResumes`, `ResumeComparison`, `types`);
  - `backup` → `history/history`; `pdf-import` (testes) → `pdf`, `cv-editor`.
- Acesso ao `localStorage` espalhado: `useCVStorage`, `useCVHistory`, `chatHistory`, `useAISettings`, `i18n/config`, `LanguageSelector`.

## Tarefas (branch sugerida: `refactor/module-boundaries`)

- [ ] **A1 (S)** `src/shared/resume/` (domínio do currículo usado por várias features): mover `ResumeContent`, `contentOf`, `compareResumes` e o tipo `JobAnalysis`. Desfaz o ciclo `ai` ↔ `history`. Verif.: tsc, testes, nenhum import de `history` dentro de `ai` e vice-versa.
- [ ] **A2 (S)** `index.ts` por feature com só o que outras partes usam (componentes de tela, hooks, funções públicas). `app/` e outras features importam só de `@/features/<nome>`.
- [ ] **A3 (XS)** Regra no ESLint (`no-restricted-imports`, já usado no projeto) proibindo `@/features/*/*` fora da própria feature. Testes podem ser exceção.
- [ ] **A4 (M)** Porta de armazenamento: `shared/storage` com `readJSON` / `writeJSON` (quota, JSON inválido) e cada feature com seu repositório (`cvRepository`, `historyRepository`, `chatRepository`, `settingsRepository`). Os hooks passam a usar o repositório; testes usam um armazenamento em memória.
- [ ] **A5 (S)** Separar `domain` e `ui` dentro das features maiores (`ai`, `pdf-import`), só onde já há mistura: arquivos puros em `domain/`, componentes em `ui/`. Sem pasta vazia por convenção.
- [ ] **Docs** `docs/architecture.md`: camadas, regra de importação e o que fica em `shared/`.

Ordem: A1 → A2 → A3 (cada um pequeno, sem mudança de comportamento); A4 e A5 depois, se ainda fizer sentido.

## Why it was not done

- The folder structure has already been reorganized, and what this spec proposed brings no gain now.
- The app is small (about 12 thousand lines) and has no back-end. Layers, repositories and `domain/` and `ui/` folders would add complexity without solving a concrete problem.
- It may make sense again if the project grows, for example with a back-end or more features depending on each other.
- The other pending items went to [008](../008-pending-items/spec.md).
