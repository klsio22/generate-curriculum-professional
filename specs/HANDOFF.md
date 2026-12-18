# Handoff

Passagem de bastão entre sessões e agentes. Leia antes de começar e registre aqui o fim de cada tarefa.

## Estado em 2026-12-15

- A `main` tem todas as funcionalidades dos planos marcados como concluídos em [README.md](README.md). A última foi a verificação de ATS ([#15](https://github.com/klsio22/generate-curriculum-professional/pull/15)).
- Dois PRs de organização estão abertos para o TCC e o portfólio: `ci/github-actions` e `docs/ai-usage`.

## Tarefas

### CI com GitHub Actions: PARCIAL

- **Feito:** `.github/workflows/ci.yml` roda `npm ci`, `tsc -b`, lint, testes e build em todo PR e em push na `main`, com permissão só de leitura e actions fixadas por SHA. A versão do Node vem do `.nvmrc` (26). O README ganhou o badge e a seção "Continuous integration".
- **Verificado:** localmente na branch, `tsc -b`, lint, 200 testes em 22 arquivos e build passaram.
- **Falta:** enviar a branch. O token do `gh` não tem o escopo `workflow`, que o GitHub exige para arquivos em `.github/workflows/`. Depois do push, abrir o PR e conferir se o CI fica verde.

### Registro do uso de IA e versionamento das specs: CONCLUÍDA (aguardando revisão no PR)

- **Feito:** `specs/` e `.claude/skills/` e `.claude/references/` passam a ser versionados, enquanto `.claude/worktrees/` e `.claude/settings.local.json` continuam ignorados. Criados [README.md](README.md) (índice com status), este handoff e [docs/uso-de-ia.md](../docs/uso-de-ia.md).
- **Falta:** o autor revisar no PR se as ferramentas de IA citadas em `docs/uso-de-ia.md` estão completas.

## Próximos passos

Pendências que sobraram dos planos concluídos:

- [ ] `index.html` com `lang="en"` fixo; deveria acompanhar o idioma escolhido ([todo.md](todo.md)).
- [ ] Testar "Adaptar para vaga" e "Corrigir com a IA" do ATS com uma chave real de IA ([todo.md](todo.md), [#15](https://github.com/klsio22/generate-curriculum-professional/pull/15)).
- [ ] Preview com visualizador próprio (`pdfjs-dist`) em vez do visualizador do navegador ([ai-refine-todo.md](ai-refine-todo.md)).
- [ ] Organização por camadas, tarefas A1 a A5 ([architecture-plan.md](architecture-plan.md)).
- [ ] Padrões do repositório: arquivo `LICENSE` (o README cita MIT, mas o arquivo não existe), `CONTRIBUTING.md`, templates de PR e de issue, Dependabot e cobertura de testes no CI.
