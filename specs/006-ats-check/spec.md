# Spec (próxima PR): Verificação de ATS

Status: OK, concluída no [#15](https://github.com/klsio22/generate-curriculum-professional/pull/15).

Branch: `feature/ats-check` (criada em 2026-11-18 a partir da main, worktree `.claude/worktrees/feature-ats-check`). Reaproveita `extractPdf` e `parseResume`.

## Contexto

Ferramentas como Jobscan e Resume Worded simulam um ATS: extraem o texto do PDF, comparam palavras-chave com a vaga e checam formatação. Nenhuma testa um ATS real (Gupy, Workday, Greenhouse), e cada um lê de um jeito. A nota é sempre heurística; a tela deve dizer isso.

## Proposta

1. **Ida e volta:** gerar o PDF do currículo aberto, extrair o texto e ler com o mesmo leitor da importação; comparar com os dados do formulário e mostrar o que uma máquina lê:
   - nome, e-mail, telefone e links encontrados;
   - seções reconhecidas pelos títulos;
   - datas legíveis em cada experiência e formação;
   - acentos e caracteres extraídos corretamente (fonte/encoding);
   - ordem de leitura.
2. **Palavras-chave da vaga:** colar a vaga e ver a cobertura (`keywords.ts`). Extração das palavras-chave com IA (já existe) ou lista digitada pelo usuário.
3. **Checagens simples:** número de páginas, seções vazias, itens sem data, metadados do PDF, nome do arquivo.

## Em aberto

- Onde fica a tela: botão no cabeçalho ou etapa extra no "Adaptar para vaga".
- Se a nota é um número ou só uma lista de itens ok / atenção.


## Fase 1 (pedido de 2026-11-18): modelo de exemplo pronto para ATS

Objetivo do usuário: o currículo de exemplo (`defaultCV.ts`) passar em "100% das ATS".

Não existe nota oficial de ATS: cada sistema (Gupy, Workday, Greenhouse...) lê de um jeito e a pontuação de palavras-chave depende da vaga. O que dá para garantir e medir é **100% de uma lista de requisitos de leitura**, verificada por teste automático (gerar o PDF, extrair o texto, ler com `parseResume` e conferir campo a campo).

### Diagnóstico do PDF atual (pdftotext/pdffonts do modelo)

Já atende: uma coluna, texto real selecionável, ordem de leitura correta, títulos de seção padrão, sem tabelas nem imagens com texto, fontes padrão (Helvetica) com acentos extraídos certo, metadados (Title, Author, Keywords).

Problemas no conteúdo do exemplo:

| # | Problema | Correção proposta |
|---|---|---|
| A1 | Links saem como "usuario-linkedin", "usuario", "meu-portfolio": quem lê só o texto perde o endereço | Nome a exibir = endereço curto (`linkedin.com/in/catarina-dantas`, `github.com/catarinadantas`, `catarinadantas.dev`) |
| A2 | Endereço vazio: ATS filtra por cidade | `São José dos Campos, SP` |
| A3 | Datas no futuro (2026 a 2038): tempo de experiência impossível | Datas passadas e coerentes (formação 2014–2020, experiência 2018–Atual) |
| A4 | Formatos de data misturados ("Maio de 2030" e "Jan 2034") | Um só formato: `Mai 2020` |
| A5 | Telefone fora do padrão BR ("(12) 456-7890") | `(12) 98765-4321` |
| A6 | Tópicos da formação em inglês num currículo pt-BR | Traduzir |
| A7 | Competências genéricas, sem as tecnologias citadas no perfil (C#, Java, Ruby) | Lista de hard skills coerente com perfil e experiências |
| A8 | Experiências sem marcadores; competências interpessoais em parágrafos longos na 1ª pessoa | Subtítulo "Principais resultados:" + itens com • (depende de `refactor/pdf-description`); interpessoais em itens curtos |
| A9 | Cargo em CAIXA ALTA no formulário | `Desenvolvedora de Software` (o PDF já estiliza) |

### Tarefas

- [x] **F1** Teste "checklist ATS" (`atsChecklist.test.tsx`): PDF do exemplo → texto → `parseResume`; conferir contato completo (e-mail, telefone, cidade, URLs legíveis no texto), seções reconhecidas, datas legíveis e no passado, um formato de data, sem campos vazios, nenhum caractere perdido.
- [x] **F2** Ajustar `defaultCV.ts` (A1–A9) até o F1 passar; atualizar `roundTrip.test.tsx` se depender do texto antigo.
- [x] **F3** Docs: requisitos de ATS que o modelo atende, em `docs/`.
- [x] Fase 2: tela "Analisar para ATS" no menu ▾ da IA, lista com contagem (decidido em 2026-11-18), `src/features/ats/`.

### Em aberto

- A8 usa os itens com • da `refactor/pdf-description`: fazer a Fase 1 depois do merge dela, ou rebasear.
- A1 só no exemplo, ou também mudar o PDF para sempre imprimir o endereço do link (perde o "nome a exibir").
