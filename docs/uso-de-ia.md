# Uso de IA no desenvolvimento

Este projeto foi desenvolvido com apoio de assistentes de IA para programação. Este documento registra como eles foram usados, que regras seguiram e onde fica a revisão humana. O objetivo é deixar o processo transparente para quem avalia o código.

> Não confundir com a funcionalidade "Adaptar para vaga", em que o **usuário do app** usa uma IA com a própria chave. Ela está descrita em [ia-adaptacao-vaga.md](ia-adaptacao-vaga.md).

## Ferramentas

| Ferramenta | Uso |
|---|---|
| Claude Code (Anthropic) | Planejamento das specs, implementação, testes, revisão de código e documentação |
| Cursor | Edição assistida no editor |

## Fluxo de trabalho

Cada funcionalidade passou pelas mesmas etapas:

1. **Spec antes do código.** O autor descreve o que quer e a IA escreve um plano em [`specs/`](../specs/README.md): contexto, decisões, riscos e tarefas pequenas com critério de aceite. As decisões de produto ficam registradas como "decidido com o usuário".
2. **Revisão do plano.** O autor aprova, corrige ou corta o plano antes de qualquer código.
3. **Implementação em branch própria.** Uma branch por plano. Quando a branch não é a que está aberta no editor, o trabalho vai para uma worktree em `.claude/worktrees/`, para não mexer na pasta principal.
4. **Verificação a cada tarefa.** `tsc -b`, `npm run lint`, `npm test` e `npm run build`, mais SonarQube nos arquivos alterados. Fluxos de tela são conferidos no navegador.
5. **Commits e PR.** Commits convencionais, um por assunto, e um pull request com o que muda e como foi testado. O autor revisa e faz o merge. O [CI](../.github/workflows/ci.yml) roda as mesmas verificações em cada PR.
6. **Registro.** As tarefas são marcadas nas specs e o [`specs/HANDOFF.md`](../specs/HANDOFF.md) diz onde o trabalho parou, para a próxima sessão continuar sem perder contexto.

## Regras do projeto para a IA

As regras ficam versionadas em [`.claude/skills/`](../.claude/skills/), como instruções que o assistente carrega quando a tarefa pede:

| Skill | O que garante |
|---|---|
| `planning-and-task-breakdown` | Planos divididos em tarefas pequenas, ordenadas e verificáveis |
| `no-code-comments` | Código sem comentários: nomes e estrutura explicam a intenção |
| `sonar-check` | Nenhum apontamento do SonarQube nos arquivos alterados |
| `git-worktree` | Worktrees só dentro de `.claude/worktrees/`, sem misturar branches |
| `commit` | Commits separados por assunto, só quando o autor pede |
| `open-pr` | PR com título igual ao nome da branch e descrição com testes feitos |

A [definição de pronto](../.claude/references/definition-of-done.md) vale para toda mudança: critérios de aceite atendidos, testes passando, lint limpo e docs atualizadas.

## Revisão humana e autoria

- Nenhuma mudança entra sem a aprovação do autor: o plano é aprovado antes, e o merge é feito pelo autor.
- Os commits levam só a identidade do autor, sem coautoria de IA. A responsabilidade pelo código é do autor.
- A IA não faz merge, não força push e não publica nada sem pedido explícito.

## Limites e cuidados

- **Código gerado pode estar errado.** Por isso cada tarefa tem teste automático e critério de aceite, e o CI bloqueia o que não passa.
- **Segurança.** O código segue a OWASP (Top 10 e LLM Top 10). Exemplos: a chave de API do usuário fica só no navegador e nunca é registrada em log, e o CI roda com permissão só de leitura.
- **Dados pessoais.** Nenhum currículo real foi usado nos testes. O currículo de exemplo é fictício.
