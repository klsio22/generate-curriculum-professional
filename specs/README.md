# Specs

Planos escritos antes de cada funcionalidade, com as tarefas marcadas conforme foram feitas. Cada plano virou uma branch e um pull request. Como esses documentos guiam o trabalho com IA, eles estão explicados em [docs/uso-de-ia.md](../docs/uso-de-ia.md).

Antes de continuar qualquer trabalho, leia o [HANDOFF.md](HANDOFF.md), que registra onde a última tarefa parou.

## Índice

| Assunto | Plano | Tarefas | Status | Pull request |
|---|---|---|---|---|
| Adaptar currículo para uma vaga com IA (BYOK, sem back-end) | [plan.md](plan.md) | [todo.md](todo.md) | Concluído | [#7](https://github.com/klsio22/generate-curriculum-professional/pull/7) (empilhado sobre o [#6](https://github.com/klsio22/generate-curriculum-professional/pull/6)) |
| Componentes com Ant Design | [componentes-plan.md](componentes-plan.md) | [componentes-todo.md](componentes-todo.md) | Concluído | [#8](https://github.com/klsio22/generate-curriculum-professional/pull/8) |
| Importar currículo em PDF | [pdf-import-plan.md](pdf-import-plan.md) | [pdf-import-todo.md](pdf-import-todo.md) | Concluído | [#10](https://github.com/klsio22/generate-curriculum-professional/pull/10) |
| Tradução, histórico e chat de ajustes com IA | [ai-refine-plan.md](ai-refine-plan.md) | [ai-refine-todo.md](ai-refine-todo.md) | Concluído, com 2 itens para o futuro | [#12](https://github.com/klsio22/generate-curriculum-professional/pull/12), [#13](https://github.com/klsio22/generate-curriculum-professional/pull/13), [#14](https://github.com/klsio22/generate-curriculum-professional/pull/14) |
| Funções que montam JSX dentro dos componentes | [code-structure-plan.md](code-structure-plan.md) | no próprio plano | Concluído | commits direto na `main` (`1f0f64a`, `cb8a043`, `a1e8b8f`) |
| Verificação de ATS | [ats-check-plan.md](ats-check-plan.md) | no próprio plano | Concluído | [#15](https://github.com/klsio22/generate-curriculum-professional/pull/15) |
| Organização por camadas (versão leve) | [architecture-plan.md](architecture-plan.md) | no próprio plano | Planejado, nada feito | — |
| CI com GitHub Actions | — | — | Concluído | [#17](https://github.com/klsio22/generate-curriculum-professional/pull/17) |
| Acabamento do repositório (README, licença, prints, dependências) | | | Em revisão | `chore/repo-polish` |
| Registro do uso de IA e versionamento das specs | — | — | Concluído | [#16](https://github.com/klsio22/generate-curriculum-professional/pull/16) |

Os itens que ficaram em aberto dentro de planos concluídos estão listados em [HANDOFF.md](HANDOFF.md), na seção "Próximos passos".

## Como uma spec é usada

1. **Plano** (`*-plan.md`): contexto, decisões tomadas com o autor, riscos e o que fica fora.
2. **Tarefas** (`*-todo.md` ou uma seção do plano): cada tarefa tem tamanho (XS a M), critério de aceite e como verificar (`tsc -b`, lint, testes, build).
3. **Branch e PR**: uma branch por plano, com o título do PR igual ao nome da branch.
4. **Registro**: as tarefas são marcadas `[x]` conforme os commits entram, e o [HANDOFF.md](HANDOFF.md) diz onde o trabalho parou.

Daqui em diante, specs novas ficam em `specs/NNN-assunto/spec.md`. As antigas mantêm os nomes atuais, porque os planos e os PRs se referem a elas por esses caminhos.
