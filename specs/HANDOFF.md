# Handoff

Passagem de bastão entre sessões e agentes. Leia antes de começar e registre aqui o fim de cada tarefa.

## Estado em 2026-12-18

- A `main` tem todas as funcionalidades dos planos marcados como concluídos em [README.md](README.md). A última foi a verificação de ATS ([#15](https://github.com/klsio22/generate-curriculum-professional/pull/15)), seguida do registro do uso de IA ([#16](https://github.com/klsio22/generate-curriculum-professional/pull/16)).
- O PR `ci/github-actions` está aberto para revisão.

## Tarefas

### CI com GitHub Actions: CONCLUÍDA (aguardando revisão no PR)

- **Feito:** `.github/workflows/ci.yml` roda `npm ci`, `tsc -b`, lint, testes e build em todo PR e em push na `main`, com permissão só de leitura e actions fixadas por SHA. A versão do Node vem do `.nvmrc` (26). O README ganhou o badge e a seção "Continuous integration".
- **Branch:** em 2026-12-18 a `main` (depois do #16) foi incorporada à `ci/github-actions` por merge, sem conflitos.
- **Verificado:** localmente na branch atualizada, com Node 26.13.1, `npm ci`, `tsc -b`, lint, 200 testes em 22 arquivos e build passaram.
- **Envio:** o token do `gh` não tem o escopo `workflow`, que o GitHub exige para arquivos em `.github/workflows/` enviados por HTTPS. A branch foi enviada por SSH (`git@github.com:klsio22/generate-cv.git`), sem alterar o remote `origin`.
- **Falta:** o autor revisar e fazer o merge do PR `ci/github-actions`.

### Registro do uso de IA e versionamento das specs: CONCLUÍDA

- **Feito:** `specs/` e `.claude/skills/` e `.claude/references/` passam a ser versionados, enquanto `.claude/worktrees/` e `.claude/settings.local.json` continuam ignorados. Criados [README.md](README.md) (índice com status), este handoff e [docs/uso-de-ia.md](../docs/uso-de-ia.md).
- **Merge:** entrou na `main` pelo [#16](https://github.com/klsio22/generate-curriculum-professional/pull/16).

## Próximos passos

Pendências que sobraram dos planos concluídos:

- [ ] `index.html` com `lang="en"` fixo; deveria acompanhar o idioma escolhido ([todo.md](todo.md)).
- [ ] Testar "Adaptar para vaga" e "Corrigir com a IA" do ATS com uma chave real de IA ([todo.md](todo.md), [#15](https://github.com/klsio22/generate-curriculum-professional/pull/15)).
- [ ] Preview com visualizador próprio (`pdfjs-dist`) em vez do visualizador do navegador ([ai-refine-todo.md](ai-refine-todo.md)).
- [ ] Organização por camadas, tarefas A1 a A5 ([architecture-plan.md](architecture-plan.md)).
- [ ] Padrões do repositório: arquivo `LICENSE` (o README cita MIT, mas o arquivo não existe), `CONTRIBUTING.md`, templates de PR e de issue, Dependabot e cobertura de testes no CI.
