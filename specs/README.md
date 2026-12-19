# Specs

Planos escritos antes de cada funcionalidade, com as tarefas marcadas conforme foram feitas. Cada plano virou uma branch e um pull request. Como esses documentos guiam o trabalho com IA, eles estão explicados em [docs/uso-de-ia.md](../docs/uso-de-ia.md).

Antes de continuar qualquer trabalho, leia o [HANDOFF.md](HANDOFF.md), que registra onde a última tarefa parou.

## Índice

| Spec | Assunto | Tarefas | Status | Pull request |
|---|---|---|---|---|
| [001](001-ai-job-tailoring/spec.md) | Adaptar currículo para uma vaga com IA (BYOK, sem back-end) | [todo.md](001-ai-job-tailoring/todo.md) | Concluído | [#7](https://github.com/klsio22/generate-curriculum-professional/pull/7) (empilhado sobre o [#6](https://github.com/klsio22/generate-curriculum-professional/pull/6)) |
| [002](002-antd-components/spec.md) | Componentes com Ant Design | [todo.md](002-antd-components/todo.md) | Concluído | [#8](https://github.com/klsio22/generate-curriculum-professional/pull/8) |
| [003](003-pdf-import/spec.md) | Importar currículo em PDF | [todo.md](003-pdf-import/todo.md) | Concluído | [#10](https://github.com/klsio22/generate-curriculum-professional/pull/10) |
| [004](004-ai-refine/spec.md) | Tradução, histórico e chat de ajustes com IA | [todo.md](004-ai-refine/todo.md) | Concluído, com 2 itens para o futuro | [#12](https://github.com/klsio22/generate-curriculum-professional/pull/12), [#13](https://github.com/klsio22/generate-curriculum-professional/pull/13), [#14](https://github.com/klsio22/generate-curriculum-professional/pull/14) |
| [005](005-code-structure/spec.md) | Funções que montam JSX dentro dos componentes | na própria spec | Concluído | commits direto na `main` (`1f0f64a`, `cb8a043`, `a1e8b8f`) |
| [006](006-ats-check/spec.md) | Verificação de ATS | na própria spec | Concluído | [#15](https://github.com/klsio22/generate-curriculum-professional/pull/15) |
| [007](007-architecture-layers/spec.md) | Organização por camadas (versão leve) | na própria spec | Não feito (sem necessidade agora) | |
| [008](008-pending-items/spec.md) | Pendências dos planos concluídos e documentação em inglês | na própria spec | Planejado, nada feito | |

Trabalhos de organização sem spec própria, registrados só no [HANDOFF.md](HANDOFF.md):

| Assunto | Status | Pull request |
|---|---|---|
| Registro do uso de IA e versionamento das specs | Concluído | [#16](https://github.com/klsio22/generate-curriculum-professional/pull/16) |
| CI com GitHub Actions | Concluído | [#17](https://github.com/klsio22/generate-curriculum-professional/pull/17) |
| Acabamento do repositório (README, licença, prints, dependências) | Concluído | [#18](https://github.com/klsio22/generate-curriculum-professional/pull/18) |
| Specs em pastas numeradas | Em revisão | `docs/specs-folders` |

Os itens que ficaram em aberto dentro de planos concluídos estão listados em [HANDOFF.md](HANDOFF.md), na seção "Próximos passos".

## Como uma spec é usada

Cada spec fica na sua pasta, `specs/NNN-assunto/`, com número de 3 dígitos na ordem em que foi criada. Na raiz de `specs/` ficam só este índice e o [HANDOFF.md](HANDOFF.md).

1. **Spec** (`NNN-assunto/spec.md`): linha `Status:`, contexto, decisões tomadas com o autor, riscos e o que fica fora.
2. **Tarefas** (`NNN-assunto/todo.md` ou uma seção da spec): cada tarefa tem tamanho (XS a M), critério de aceite e como verificar (`tsc -b`, lint, testes, build).
3. **Branch e PR**: uma branch por plano, com o título do PR igual ao nome da branch.
4. **Registro**: as tarefas são marcadas `[x]` conforme os commits entram, e o [HANDOFF.md](HANDOFF.md) diz onde o trabalho parou.

As specs antigas tinham nomes soltos (`plan.md`, `componentes-plan.md` e outros) e foram movidas para as pastas numeradas em 2026-12-18. Os PRs antigos no GitHub ainda citam os caminhos de antes.
