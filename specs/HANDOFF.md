# Handoff

Passagem de bastão entre sessões e agentes. Leia antes de começar e registre aqui o fim de cada tarefa.

Atualizado em 2026-12-18.

## Agora

- A `main` tem todas as funcionalidades dos planos marcados como concluídos em [README.md](README.md). A última foi a verificação de ATS ([#15](https://github.com/klsio22/generate-curriculum-professional/pull/15)), seguida do registro do uso de IA ([#16](https://github.com/klsio22/generate-curriculum-professional/pull/16)) e do CI ([#17](https://github.com/klsio22/generate-curriculum-professional/pull/17)).
- O acabamento do repositório entrou pelo [#18](https://github.com/klsio22/generate-curriculum-professional/pull/18). O CI passou na `main`.
- O PR `docs/specs-folders` (specs em pastas numeradas) está aberto para revisão.

## Tarefas

### Specs em pastas numeradas (`docs/specs-folders`): CONCLUÍDA (aguardando revisão no PR)

- **Feito:** as 7 specs soltas em `specs/` foram movidas com `git mv` para `001-ai-job-tailoring` a `007-architecture-layers`, cada uma com `spec.md` (o antigo `*-plan.md`) e, quando havia, `todo.md`. Cada `spec.md` ganhou a linha `Status:`, que o hook global de início de sessão lê. Os caminhos internos e o índice ([README.md](README.md)) foram corrigidos. Este handoff passou a ter a seção "Agora". A skill do projeto `.claude/skills/planning-and-task-breakdown` agora grava em `specs/NNN-assunto/spec.md` e `todo.md`, para não espalhar arquivos de novo.
- **Verificado:** nenhum link relativo quebrado dentro de `specs/`; `~/.claude/skills/spec/scripts/status.sh` lista as 7 specs; lint e testes.
- **Falta:** o autor revisar e fazer o merge do PR `docs/specs-folders`.

### Acabamento do repositório (`chore/repo-polish`): CONCLUÍDA

- **Feito:**
  - README: clone com a URL real (`klsio22/generate-curriculum-professional`) e link para o novo arquivo [LICENSE](../LICENSE) (MIT, 2024, Klesio).
  - README: seção "Screenshots" com 4 prints em `docs/images/` (editor em português e em inglês, barra lateral e análise de ATS), tirados em 1440x900 com os dados de exemplo do app.
  - Dependências: `i18next` 25 para 27 e `react-i18next` 16 para 18, mais `npm audit fix` (`cross-spawn` e `minimatch`). O `npm audit` ficou com 0 vulnerabilidades. A versão maior pediu dois ajustes: `t(..., issue.params ?? {})` em `AtsDrawer.tsx` (tipos novos não aceitam `undefined`) e a remoção de `showSupportNotice` em `readBack.tsx` (opção removida na v26).
  - GitHub: descrição e tópicos do repositório preenchidos.
- **Verificado:** `tsc -b`, lint, 200 testes em 22 arquivos e build. No app (`vite preview`), troca de idioma PT/EN e análise de ATS funcionando.
- **Prints:** os originais e o script de captura (Chrome headless pelo protocolo de depuração, sem instalar nada) ficam em `.tmp/screenshots/`, que é ignorada pelo git.
- **Merge:** entrou na `main` pelo [#18](https://github.com/klsio22/generate-curriculum-professional/pull/18).

### CI com GitHub Actions: CONCLUÍDA

- **Feito:** `.github/workflows/ci.yml` roda `npm ci`, `tsc -b`, lint, testes e build em todo PR e em push na `main`, com permissão só de leitura e actions fixadas por SHA. A versão do Node vem do `.nvmrc` (26). O README ganhou o badge e a seção "Continuous integration".
- **Branch:** em 2026-12-18 a `main` (depois do #16) foi incorporada à `ci/github-actions` por merge, sem conflitos.
- **Verificado:** localmente na branch atualizada, com Node 26.13.1, `npm ci`, `tsc -b`, lint, 200 testes em 22 arquivos e build passaram.
- **Envio:** o token do `gh` não tem o escopo `workflow`, que o GitHub exige para arquivos em `.github/workflows/` enviados por HTTPS. A branch foi enviada por SSH (`git@github.com:klsio22/generate-cv.git`), sem alterar o remote `origin`.
- **Merge:** entrou na `main` pelo [#17](https://github.com/klsio22/generate-curriculum-professional/pull/17).

### Registro do uso de IA e versionamento das specs: CONCLUÍDA

- **Feito:** `specs/` e `.claude/skills/` e `.claude/references/` passam a ser versionados, enquanto `.claude/worktrees/` e `.claude/settings.local.json` continuam ignorados. Criados [README.md](README.md) (índice com status), este handoff e [docs/uso-de-ia.md](../docs/uso-de-ia.md).
- **Merge:** entrou na `main` pelo [#16](https://github.com/klsio22/generate-curriculum-professional/pull/16).

## Próximos passos

Pendências que sobraram dos planos concluídos:

- [ ] `index.html` com `lang="en"` fixo; deveria acompanhar o idioma escolhido ([001/todo.md](001-ai-job-tailoring/todo.md)).
- [ ] Testar "Adaptar para vaga" e "Corrigir com a IA" do ATS com uma chave real de IA ([001/todo.md](001-ai-job-tailoring/todo.md), [#15](https://github.com/klsio22/generate-curriculum-professional/pull/15)).
- [ ] Preview com visualizador próprio (`pdfjs-dist`) em vez do visualizador do navegador ([004/todo.md](004-ai-refine/todo.md)).
- [ ] Organização por camadas, tarefas A1 a A5 ([007/spec.md](007-architecture-layers/spec.md)).
- [ ] Padrões do repositório: `CONTRIBUTING.md`, templates de PR e de issue, Dependabot e cobertura de testes no CI.
