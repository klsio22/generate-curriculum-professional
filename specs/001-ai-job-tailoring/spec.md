# Plano: Adaptar currículo para uma vaga com IA (via API, sem back-end)

Status: OK, concluída no [#7](https://github.com/klsio22/generate-curriculum-professional/pull/7). Tarefas em [todo.md](todo.md).

## Contexto

O app hoje é 100% local (React + Vite, dados no `localStorage`) e só edita/exporta currículos manualmente. O objetivo é: o usuário cola a **descrição completa de uma vaga**, e uma IA externa (via API, chamada direto do navegador com a chave do próprio usuário — BYOK) lê a vaga + o **currículo base** e gera um **novo currículo adaptado**, com as palavras-chave da vaga distribuídas de forma natural, sem inventar experiências. Também preenche metadados do PDF e nome do arquivo.

Decisões já tomadas com o usuário:
- Sem back-end: BYOK, chave salva localmente.
- Provedor para validar primeiro: **OpenRouter** (código genérico, compatível com qualquer API no formato OpenAI; Gemini como preset).
- Adicionar **Vitest** (só devDependency) para a lógica pura.
- Pasta `specs/` ignorada no git (igual `.claude/`).
- Atualização de pacotes já feita fica como está (sem majors).

## Passo 0: Git / PRs (antes de implementar)

1. Na branch atual `chore/update-dependencies`:
   - Adicionar `specs/` ao `.gitignore` (junto do `.claude/` já adicionado).
   - Commit 1: `chore: update dependencies within semver ranges and fix audit vulnerabilities` (`package-lock.json`).
   - Commit 2: `chore: ignore local Claude Code and planning folders` (`.gitignore`).
   - `git push -u origin chore/update-dependencies` e `gh pr create --base main` (título/descrição em PT: o que mudou, 16 → 0 vulnerabilidades, build/lint ok, majors pendentes listados).
2. Criar a branch `feature/ai-job-tailoring` **a partir de `chore/update-dependencies`**. Ao final, abrir PR **empilhado** com `--base chore/update-dependencies`; quando o usuário fizer merge da PR de dependências na `main`, o GitHub redireciona a base para `main` automaticamente (se a branch de base for apagada no merge) — ou eu redireciono com `gh pr edit --base main`.
3. Gerar `specs/plan.md` e `specs/todo.md` (saída da skill planning-and-task-breakdown) com o conteúdo deste plano.

## Decisões de arquitetura

- **Cliente único no formato OpenAI** (`POST {baseUrl}/chat/completions`, `Authorization: Bearer`): presets
  - OpenRouter: `https://openrouter.ai/api/v1` (+ headers `HTTP-Referer` e `X-Title`)
  - Gemini: `https://generativelanguage.googleapis.com/v1beta/openai`
  - Personalizado: baseUrl livre (ex.: Ollama local).
  Modelo é campo livre, com botão para listar modelos via `GET {baseUrl}/models`.
- **Duas chamadas**: (1) análise da vaga → JSON `JobAnalysis`; (2) adaptação → JSON no formato `CVData`. Usa `response_format: { type: 'json_object' }` + extração tolerante a ```json fences + 1 nova tentativa se o JSON vier inválido.
- **Trava contra invenção em código, não só no prompt** (`mergeTailoredCV`): dados de contato, nomes de empresas, cargos, instituições, datas e `id`s vêm sempre do currículo base. A IA só pode reescrever textos (objetivo, `jobTitle`, descrições, achievements, skills, soft skills) e reordenar/omitir itens existentes — itens com `id` desconhecido são descartados.
- **Nunca altera o original**: resultado salvo como novo `SavedCV` ("<título base> — <vaga>"), com `meta` opcional.
- **Novo campo opcional** em `SavedCV` (`src/types/cv.ts`): `meta?: { targetJob?: string; company?: string; keywords?: string[]; sourceCvId?: string; createdByAI?: boolean }`. Compatível com import/export atual (`sanitizeImportedCV` já faz spread de `...candidate`).
- **Contagem de palavras-chave é feita em código** (sem IA), case/acento-insensível, com suporte a termos como `C#`, `Node.js`, `CI/CD`.
- **Chave de API**: `localStorage` (`ai-settings`), campo `type="password"`, aviso de privacidade, botão "Esquecer chave", nunca logada no console.

## Estrutura de pastas (T0)

Problema: a raiz de `src/` mistura o ponto de entrada (`main.tsx`) com o componente principal (`App.tsx`), o CSS global (`index.css`) e os tipos (`types.ts`); os componentes ficam todos numa pasta só, sem separar o que é de cada funcionalidade. Com IA e backup chegando, isso só piora.

Proposta: **só o `main.tsx` na raiz de `src/`**, e o resto organizado **por funcionalidade** (`features/`), com o que é compartilhado em `shared/`. Dentro de cada feature os arquivos ficam planos (sem subpastas de 1 arquivo só). Imports com alias `@/` (ex.: `@/features/pdf/CVDocument`) em vez de `../../`.

```
src/
├── main.tsx                     ← único arquivo na raiz (monta o app)
├── app/                         ← "cola" das features: layout e modais
│   ├── App.tsx
│   └── AppHeader.tsx
├── features/
│   ├── cv-editor/               ← editar e gerenciar currículos
│   │   ├── CVForm.tsx
│   │   ├── Sidebar.tsx
│   │   ├── useCVStorage.ts
│   │   └── defaultCV.ts
│   ├── pdf/                     ← gerar e visualizar o PDF
│   │   ├── CVDocument.tsx
│   │   ├── PDFPreview.tsx
│   │   ├── pdfStyles.ts
│   │   └── textUtils.ts
│   ├── backup/                  ← (T9) salvar/restaurar backup
│   │   ├── backup.ts (+ .test.ts)
│   │   └── RestoreBackupModal.tsx
│   └── ai/                      ← (T2–T7) adaptar para vaga
│       ├── AISettingsModal.tsx
│       ├── TailorJobModal.tsx
│       ├── useAISettings.ts
│       ├── client.ts (+ .test.ts)
│       ├── prompts.ts
│       ├── parse.ts (+ .test.ts)
│       ├── keywords.ts (+ .test.ts)
│       └── types.ts
├── shared/
│   └── components/              ← UI genérica, sem regra de negócio
│       ├── Modal.tsx
│       └── LanguageSelector.tsx
├── i18n/                        ← sem mudança
│   ├── config.ts
│   └── locales/ (pt-BR.ts, en.ts)
├── styles/
│   └── index.css                ← CSS global (antes na raiz)
└── types/
    └── cv.ts                    ← tipos do currículo (antes src/types.ts)
```

Quem depende de quem (as setas apontam para o que é importado; feature não importa outra feature, só `shared/` e `types/`; quem junta tudo é o `app/`):

```mermaid
flowchart TD
    main["main.tsx"] --> app["app/<br/>App.tsx · AppHeader.tsx"]
    main --> i18n["i18n/"]
    main --> styles["styles/index.css"]

    app --> editor["features/cv-editor"]
    app --> pdf["features/pdf"]
    app --> backup["features/backup (T9)"]
    app --> ai["features/ai (T2–T7)"]

    editor --> shared["shared/components<br/>Modal · LanguageSelector"]
    backup --> shared
    ai --> shared
    app --> shared

    editor --> types["types/cv.ts"]
    pdf --> types
    backup --> types
    ai --> types
```

Mudanças da T0:
- `git mv` de cada arquivo para o novo lugar (preserva o histórico) e ajuste dos imports.
- Alias `@/` → `src/` em `vite.config.ts` (`resolve.alias`) e `tsconfig.app.json` (`paths`); o Vitest herda do Vite.
- `main.tsx` passa a importar `@/styles/index.css` e `@/app/App`.
- Remover `src/assets/react.svg` (resto do template do Vite, não é usado).
- Atualizar a árvore de pastas no `README.md`, `docs/arquitetura.md` e `docs/componentes.md`.
- Sem mudança de comportamento: é só mover arquivos.

## Arquivos (novos e alterados)

Caminhos já na estrutura nova da T0.

Novos:
- `src/features/ai/types.ts` — `AISettings`, `AIProviderPreset`, `JobAnalysis`, `KeywordItem { term, category, priority }`.
- `src/features/ai/client.ts` — `chatJSON(settings, messages, { signal })`, `listModels`, `testConnection`; mapeia erros (401 chave inválida, 402/429 cota, falha de rede/CORS, timeout) para mensagens i18n.
- `src/features/ai/prompts.ts` — `buildAnalysisMessages(jobDescription)`, `buildTailorMessages(baseCV, analysis, language)`.
- `src/features/ai/parse.ts` — `extractJSON`, `parseJobAnalysis`, `mergeTailoredCV(base, aiOutput)`.
- `src/features/ai/keywords.ts` — `computeKeywordCoverage(cv, keywords)` → contagem por termo e seções onde aparece.
- `src/features/ai/useAISettings.ts` — ler/salvar/limpar configurações.
- `src/features/ai/AISettingsModal.tsx` — provedor, baseUrl, chave, modelo, "Testar conexão".
- `src/features/ai/TailorJobModal.tsx` — textarea da vaga (limite ~15k caracteres), seleção do currículo base (padrão: ativo), idioma de saída (padrão: idioma da vaga), progresso por etapa, resultado (análise, cobertura, antes/depois), "Salvar como novo currículo".
- Testes `*.test.ts` ao lado de `parse.ts`, `keywords.ts`, `client.ts` (fetch mockado).

Alterados:
- `src/shared/components/Modal.tsx` — props opcionais `footer`, `size` e `aria-labelledby`/foco inicial, mantendo o uso atual de confirmação intacto.
- `src/features/cv-editor/useCVStorage.ts` — `addCV(cv: SavedCV)` reutilizando a action `CREATE` existente (já seleciona o novo CV; o `useEffect` de `reset` em `App.tsx` carrega o formulário).
- `src/app/AppHeader.tsx` — botões "Adaptar para vaga" (ícone `Sparkles`) e "Configurar IA" (`Settings`), nas versões desktop e mobile; `fileName` usa `meta` quando existir.
- `src/features/pdf/CVDocument.tsx` — `<Document title author subject keywords language>` a partir de `data` e `data.meta`.
- `src/app/App.tsx` — estado dos dois modais novos.
- `src/types/cv.ts`, `src/i18n/locales/pt-BR.ts`, `src/i18n/locales/en.ts` — campo `meta` e chaves `ai.*`.
- `package.json` — `vitest` em devDependencies e script `"test": "vitest run"`.
- `docs/ia-adaptacao-vaga.md` (novo) + `README.md` (linha na tabela de features).

## Tarefas

### Fase 1 — Fundação
- [ ] **T0 (M) — Reorganizar a estrutura de pastas.** Ver seção "Estrutura de pastas (T0)". Commit próprio (`refactor: reorganize src by feature`), sem mudar comportamento. Aceite: só `main.tsx` na raiz de `src/`; imports com `@/`; app funciona igual. Verif.: `npm run build`, `npm run lint`; manual: editar, trocar de currículo, gerar PDF, importar/exportar. *Primeiro de propósito: as tarefas seguintes já criam arquivos no lugar certo.*
- [ ] **T1 (XS) — Vitest.** Instalar `vitest`, script `test`, um teste trivial. Aceite: `npm test` roda e passa. Verif.: `npm test`, `npm run build`.
- [ ] **T2 (M) — Cliente de IA + configurações (fatia ponta a ponta).** `types.ts`, `client.ts`, `useAISettings.ts`, `AISettingsModal.tsx`, ajuste do `Modal`, botão no header, i18n. Aceite: salvar provedor/chave/modelo; "Testar conexão" com OpenRouter mostra sucesso ou erro legível (chave inválida, sem rede); "Esquecer chave" limpa. Verif.: testes do client com fetch mockado; teste manual com chave real do OpenRouter. *Alto risco (CORS/formatos) → primeiro de propósito.*

**Checkpoint 1:** build + lint + testes ok; conexão real com OpenRouter funcionando; revisão com o usuário.

### Fase 2 — Fluxo principal
- [ ] **T3 (M) — Análise da vaga.** `prompts.ts` (análise), `parseJobAnalysis`, `TailorJobModal` etapa 1. Aceite: colar vaga → lista de palavras-chave por categoria/prioridade, cargo, empresa e senioridade; JSON inválido gera nova tentativa e depois erro claro. Verif.: testes de `extractJSON`/`parseJobAnalysis`; manual com 2 vagas reais.
- [ ] **T4 (M) — Gerar e salvar currículo adaptado.** Prompt de adaptação, `mergeTailoredCV`, `addCV`, campo `meta`, etapa 2 do modal. Aceite: gera um novo currículo selecionado automaticamente, base intacto; contato/empresas/datas/ids idênticos ao base mesmo que a IA tente mudar; itens inventados descartados. Verif.: testes de `mergeTailoredCV` com saída "maliciosa" da IA; manual.

**Checkpoint 2:** fluxo completo (vaga → currículo novo → PDF) funcionando com OpenRouter; revisão com o usuário.

### Fase 3 — Qualidade do resultado
- [ ] **T5 (S) — Cobertura de palavras-chave.** `keywords.ts` + painel no modal (cobertas ✓ com contagem, ausentes ✗ com dica "adicione ao currículo base se você domina"). Verif.: testes com acentos, `C#`, `Node.js`, `CI/CD`.
- [ ] **T6 (S) — Metadados do PDF + nome do arquivo.** `CVDocument` e `AppHeader`. Aceite: PDF exportado mostra título/autor/assunto/keywords nas propriedades; nome tipo `Nome_Cargo_Empresa.pdf`. Verif.: abrir propriedades do PDF.
- [ ] **T7 (S) — Revisão antes/depois.** Comparação por seção (objetivo, skills, cada experiência) antes de salvar; botões "Salvar" e "Descartar".
- [ ] **T8 (S) — Documentação.** `docs/ia-adaptacao-vaga.md` (como obter chave, privacidade, limitações), README, conferir textos em `en`.
- [ ] **T9 (M) — Backup claro (antigo "Importar/Exportar JSON").** Independente da IA; pode ser feita a qualquer momento depois da T2 (reutiliza o `Modal` com `footer`). Detalhes na seção "Backup dos currículos" abaixo. Aceite: (1) um usuário leigo entende para que servem os botões sem saber o que é JSON; (2) importar nunca apaga currículos sem confirmação explícita; (3) feedback sem `alert()`, anunciado por leitor de tela. Verif.: testes de `mergeImportedCVs` (ids repetidos, lista vazia); manual: backup → limpar dados → restaurar; navegação só por teclado; NVDA/Orca lê o resultado.

**Checkpoint final:** todos os critérios de aceite + Definition of Done; abrir PR empilhado de `feature/ai-job-tailoring`.

## Backup dos currículos (T9)

Problema: "Importar JSON" e "Exportar JSON" são termos técnicos; o usuário não sabe o que é o arquivo nem para que serve. Além disso, **importar hoje substitui todos os currículos atuais sem confirmação** (`importCVs` → action `RESET` em `src/hooks/useCVStorage.ts`) e o feedback usa `globalThis.alert` (`src/App.tsx`).

Mudanças:
- **Nomes que dizem o que fazem:** "Exportar JSON" → **"Salvar backup"**; "Importar JSON" → **"Restaurar backup"** (en: "Save backup" / "Restore backup"). Agrupar os dois num menu **"Backup"** no header, liberando espaço para os botões de IA.
- **Explicação curta no próprio menu/botão** (texto visível + `aria-describedby`, não só `title`): "Baixa um arquivo com todos os seus currículos. Use para guardar uma cópia ou levar para outro navegador/computador." e "Abre um arquivo de backup salvo antes."
- **Aviso de por que importa:** os dados ficam só neste navegador; limpar os dados do navegador apaga os currículos. Mostrar isso no menu Backup (uma linha) e na documentação.
- **Restaurar com confirmação:** modal mostrando o que tem no arquivo (quantos currículos, títulos, data do backup `exportedAt`) e duas opções:
  - **"Adicionar aos meus currículos"** (padrão, seguro): junta com os atuais; currículos com `id` repetido recebem novo `id` e o título ganha "(restaurado)". Nova função `mergeImportedCVs` em `useCVStorage`.
  - **"Substituir tudo"** (destrutivo, botão vermelho): comportamento atual, com o texto "Os N currículos atuais serão apagados".
- **Feedback acessível:** trocar os `alert()` por um aviso na tela com `role="status"`/`aria-live="polite"` (sucesso) e `role="alert"` (erro), com mensagens claras ("Este arquivo não é um backup deste app").
- **Nome do arquivo em português:** `resume-backup-AAAA-MM-DD.json` → `curriculos-backup-AAAA-MM-DD.json` (en mantém `resume-backup-…`). O import continua aceitando os dois.
- Mover `sanitizeImportedCV` e o parsing de `src/app/App.tsx` para `src/features/backup/backup.ts` (com testes), deixando o `App` menor.

Arquivos: `src/app/App.tsx`, `src/app/AppHeader.tsx`, `src/features/cv-editor/useCVStorage.ts`, `src/features/backup/backup.ts` (novo) + teste, `src/features/backup/RestoreBackupModal.tsx` (novo), locales `pt-BR`/`en`, `docs/import-export-json.md`.

## Riscos e mitigações

| Risco | Impacto | Mitigação |
|---|---|---|
| CORS/formato diferente em algum provedor (ex.: endpoint OpenAI do Gemini) | Médio | Validar com OpenRouter primeiro (T2); erro de rede mapeado para mensagem clara; preset "Personalizado". |
| IA devolve JSON inválido ou fora do schema | Alto | `response_format`, extração tolerante, validação, 1 nova tentativa. |
| IA inventa experiência/skill | Alto | `mergeTailoredCV` força campos factuais do base + prompt explícito + revisão antes de salvar. |
| Chave exposta (XSS/extensões) | Médio | Aviso na tela, "Esquecer chave", nunca logar; documentado. |
| Texto adaptado maior estoura o layout do PDF | Baixo | Limites de tamanho no prompt; revisão no preview existente. |
| Corrida do `skipSaveRef`/`reset` ao trocar para o CV novo | Baixo | Reutilizar a action `CREATE` + efeito de `reset` já existentes; teste manual. |
| Restaurar backup apaga currículos atuais sem aviso (comportamento atual) | Alto | T9: confirmação com prévia do arquivo e opção padrão "Adicionar" em vez de "Substituir". |

## Verificação geral

- `npm test`, `npm run lint`, `npm run build` em cada tarefa.
- `npm run dev`: configurar OpenRouter com chave real → colar uma vaga real → conferir análise, cobertura, antes/depois → salvar → currículo novo aparece na sidebar, base intacto → baixar PDF e conferir metadados e nome do arquivo.
- Salvar backup / restaurar backup (nas opções "Adicionar" e "Substituir") com um currículo que tem `meta` para garantir compatibilidade; restaurar um backup antigo (`resume-backup-…json`) também.

## Fora do escopo (próximos planos)

Melhorias gerais de UI/acessibilidade (além do backup da T9), múltiplos templates de PDF, importação do GitHub/LinkedIn, atualizações major de pacotes.
