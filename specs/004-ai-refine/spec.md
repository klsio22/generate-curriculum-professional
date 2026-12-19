# Plano: tradução, histórico e chat de ajustes com IA

Status: OK, concluída nos [#12](https://github.com/klsio22/generate-curriculum-professional/pull/12), [#13](https://github.com/klsio22/generate-curriculum-professional/pull/13) e [#14](https://github.com/klsio22/generate-curriculum-professional/pull/14), com 2 itens para o futuro em [todo.md](todo.md).

Tarefas: [todo.md](todo.md). Parte da `main` depois do merge da #11 (`fix/resume-adjustments`).

## Visão geral

Três pedidos do usuário sobre o fluxo "Adaptar para vaga":

1. **Traduzir** um currículo PT ↔ EN, sob demanda ou automaticamente quando a vaga está em outro idioma.
2. **Histórico** do que a IA gerou: o que mudou, para qual vaga, com qual modelo, e poder voltar a uma versão.
3. **Chat** para pedir ajustes pontuais ("deixa o resumo mais curto") e informar fatos novos ("eu tenho esse requisito, estudei recentemente"), sem quebrar a regra de não inventar.

A ordem é essa: o chat depende do histórico (para desfazer) e das travas de idioma (para não misturar línguas).

## O que existe hoje (e os dois problemas encontrados)

- O "Adaptar para vaga" já tem **idioma de saída** (Automático = idioma da vaga, Português, Inglês). A tradução "automática" já existe em parte.
- **Problema 1 — tradução pela metade.** `mergeTailoredCV` (`parse.ts`) sempre copia do currículo base: cargos, cursos, instituições, idiomas, datas e nomes de projeto. Então adaptar um currículo em PT para uma vaga em EN gera um currículo misturado: resumo e descrições em inglês, mas "Desenvolvedora de Software", "Ciência da Computação", "Inglês – Avançado" e "Atual" em português. Os tópicos da formação também: `mergeEducation` só aceita tópicos idênticos aos do original, então os traduzidos são descartados e voltam os em português.
- **Problema 2 — títulos do PDF seguem a interface, não o currículo.** `CVDocument` e `pdfMetadata` usam `i18n.language`. Um currículo em inglês baixado com o app em português sai com "Experiência Profissional", "Formação Acadêmica" e metadados `pt-BR`.
- Não existe histórico: o resultado da adaptação (análise, cobertura, mudanças, palavras faltando) é mostrado uma vez e se perde ao salvar; só ficam `meta.targetJob`, `company`, `keywords` e `sourceCvId`.
- Não existe chat. O cliente (`chatJSON`) já aceita uma lista de mensagens, e as travas anti-invenção de `mergeTailoredCV` podem ser reaproveitadas.

## Decisões de arquitetura

- **Idioma por currículo.** Novo campo `language?: 'pt-BR' | 'en'` em `CVData`. O PDF (títulos, rótulos, metadados) usa o idioma do currículo; sem o campo, usa o idioma da interface (compatível com currículos e backups antigos).
- **Tradução cria um currículo novo**, como a adaptação: o original nunca muda. Prompt próprio, que traduz também cargos, cursos, idiomas e datas por extenso, e mantém nomes próprios (empresas, instituições, tecnologias, projetos). Travas em código: mesmos ids e quantidade de itens; empresa, instituição e contato copiados do original.
- **Adaptar para outro idioma = traduzir + adaptar.** Quando o idioma de saída é diferente do idioma do currículo base, a adaptação passa pelas mesmas regras da tradução, para não sair misturado.
- **Histórico guardado à parte** (`localStorage`, chave `cv-history`, por id do currículo), para o currículo continuar leve. Guarda só eventos da IA: adaptação, tradução, ajuste pelo chat e restauração. Edições manuais não viram versão, porque o salvamento automático a cada campo encheria o histórico. Limite de 20 entradas por currículo. O backup passa a incluir o histórico (nova versão do formato, aceitando backups antigos).
- **Cada entrada do histórico** guarda: data, tipo, modelo, o conteúdo antes e depois (só as partes que a IA pode mudar), a lista de mudanças e, na adaptação, a vaga, a análise, a cobertura e as palavras que faltaram.
- **Chat devolve uma proposta, não altera direto.** Resposta em JSON: `{ reply, patch, declaredFacts }`. O `patch` tem o mesmo formato da adaptação e passa pelas mesmas travas. O usuário vê a proposta como antes/depois por seção e escolhe "Aplicar" ou "Descartar". Aplicar cria uma entrada no histórico, então dá para desfazer.
- **Fatos declarados.** Quando o usuário afirma algo novo ("aprendi GraphQL num curso em 2026"), o fato fica salvo no currículo (`meta.declaredFacts`) e vai no prompt como dado do usuário. A IA pode usar o currículo e esses fatos, e nada além disso. A tela mostra o que veio de fato declarado e oferece adicionar também ao currículo base.
- **Privacidade:** o chat envia o mesmo que a adaptação (`resumeForPrompt`, sem dados de contato) mais as mensagens do usuário.

## Fatias e branches

| Branch | Tarefas | Entrega |
|---|---|---|
| `feature/resume-translation` | T1–T3 | Idioma por currículo, traduzir PT ↔ EN, adaptação sem mistura de idiomas |
| `feature/ai-history` | T4–T5 | Histórico das adaptações e traduções, com restaurar versão |
| `feature/ai-refine-chat` | T6–T8 | Chat de ajustes com fatos declarados e atalho "Eu tenho isso" |

## Riscos e mitigações

| Risco | Impacto | Mitigação |
|---|---|---|
| Modelo pequeno traduz nomes próprios ("Universidade Federal" → "Federal University") | Médio | Empresa e instituição copiadas do original em código; prompt com exemplos |
| `localStorage` cheio (vaga de até 15 mil caracteres por entrada) | Médio | Limite de 20 entradas por currículo, guardar só as partes editáveis, aviso claro ao passar do limite do navegador |
| Chat usado para inventar experiência | Alto | Só o `patch` é aplicado, pelas travas de `mergeTailoredCV`; fatos novos ficam visíveis e marcados na revisão |
| Custo de tokens com conversas longas | Baixo | Mandar só as últimas mensagens e o currículo atual, não o histórico inteiro |

## Decisões do usuário (2026-11-18)

Todas as recomendações aceitas:

1. Traduzir sempre cria uma cópia.
2. Fato declarado no chat: oferecer também adicionar ao currículo base, com confirmação.
3. Histórico só de eventos da IA.
4. O chat abre a partir do "Adaptar para vaga" (fluxo da IA), para qualquer currículo; com vaga vinculada, usa a vaga como contexto.

Execução passo a passo: uma branch por vez, PR aberta ao fim de cada uma, antes de começar a próxima. A #11 já foi mergeada; `feature/resume-translation` parte da `main`.
