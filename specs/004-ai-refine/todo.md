# TODO — Tradução, histórico e chat de ajustes com IA

Plano: [spec.md](spec.md). Verificação padrão de cada tarefa: `npx tsc -b`, `npm run lint`, `npm test`, `npm run build`, Sonar nos arquivos alterados.

## Fase 1 — Idioma e tradução (`feature/resume-translation`)

- [x] **T1 (M) Idioma por currículo.** Campo `locale` em `CVData` (nome `language` confundiria com a seção Idiomas); seletor PT/EN no card "Nome do documento"; `CVDocument` e `pdfMetadata` usam o idioma do currículo (padrão: idioma da interface); backup e importação de PDF preenchem o campo.
  - Aceite: currículo em EN baixado com a interface em PT sai com títulos e metadados em inglês; currículos e backups antigos continuam abrindo iguais.
  - Verif.: testes de `pdfMetadata` e do backup; teste de ida e volta da importação em EN.
  - Arquivos: `types/cv.ts`, `CVDocument.tsx`, `pdfMetadata.ts`, `App.tsx`, `backup.ts`.
  - Depende de: nada.

- [x] **T2 (M) Traduzir currículo.** Item "Traduzir para inglês / português" no ⋯ da lista; prompt de tradução (cargos, cursos, idiomas, datas por extenso; nomes próprios mantidos); `mergeTranslatedCV` com travas (mesmos ids e itens, empresa, instituição e contato do original); revisão antes/depois; salva como cópia com `locale` e `meta.sourceCvId`.
  - Aceite: nenhum texto do idioma antigo sobra nos campos traduzíveis; empresas e instituições iguais ao original; o original não muda.
  - Verif.: testes do merge (ids extras descartados, campos protegidos); manual com um currículo real PT → EN → PT.
  - Arquivos: `ai/prompts.ts`, `ai/parse.ts`, `ai/translateResume.ts` (novo), `ai/TranslateModal.tsx` (novo), `Sidebar.tsx`.
  - Depende de: T1.

- [x] **T3 (S) Adaptar sem misturar idiomas.** Quando o idioma de saída for diferente do idioma do currículo base, a adaptação traduz também os campos protegidos (mesmas regras da T2); o currículo salvo recebe `locale`.
  - Aceite: currículo PT adaptado para uma vaga em EN sai todo em inglês, com as mesmas travas anti-invenção.
  - Verif.: teste do merge com idioma diferente; manual com vaga real em inglês.
  - Arquivos: `ai/jobTailoring.ts`, `ai/parse.ts`, `ai/TailorJobModal.tsx`.
  - Depende de: T2.

### Checkpoint 1
- [x] Verificação padrão ok; fluxo PT → EN conferido no navegador com IA simulada
- [x] Conferir com chave real (usuário)
- [x] PR #12 `feature/resume-translation` aberta
- [x] Revisão e merge da #12 (usuário)

## Fase 2 — Histórico (`feature/ai-history`)

- [x] **T4 (M) Registrar eventos da IA.** `useCVHistory` (chave `cv-history`, limite de 20 por currículo); adaptação e tradução gravam a entrada (antes/depois, mudanças, vaga, análise, cobertura, palavras faltando, modelo); excluir currículo apaga o histórico dele; backup v2 com histórico, lendo também o v1.
  - Aceite: depois de adaptar, a entrada existe com tudo o que a tela de resultado mostrava; backup antigo restaura sem erro.
  - Verif.: testes do hook (limite, exclusão) e do backup v1/v2.
  - Arquivos: `cv-editor/useCVHistory.ts` (novo), `backup/backup.ts`, `App.tsx`, `ai/TailorJobModal.tsx`.
  - Depende de: T3.

- [x] **T5 (M) Tela de histórico.** Item "Histórico" no ⋯; `Drawer` com linha do tempo; cada entrada abre o antes/depois por seção (reaproveitando a comparação do `TailorResultView`), a vaga e as palavras-chave; "Restaurar esta versão" cria uma entrada nova em vez de apagar.
  - Aceite: dá para ver o que a IA mudou em cada adaptação e voltar a uma versão anterior; navegação por teclado e leitor de tela.
  - Verif.: manual: adaptar, editar à mão, restaurar; conferir que o restaurar também vira entrada.
  - Arquivos: `cv-editor/HistoryDrawer.tsx` (novo), `ai/TailorResultView.tsx` (extrair a comparação), `Sidebar.tsx`, i18n.
  - Depende de: T4.

### Checkpoint 2
- [x] Verificação padrão ok; histórico conferido no navegador com IA simulada (backup v1/v2 coberto por testes)
- [x] PR #13 `feature/ai-history` aberta, empilhada sobre a #12
- [x] Revisão e merge (usuário)

## Fase 3 — Chat de ajustes (`feature/ai-refine-chat`)

- [x] **T6 (M) Motor do chat.** `refineResume(settings, cv, messages, { job, declaredFacts })` → `{ reply, patch, declaredFacts }`; prompt com o currículo atual, a vaga (se houver) e os fatos declarados como dados do usuário; `patch` aplicado por `mergeTailoredCV`; só as últimas mensagens vão no pedido.
  - Aceite: pedido de ajuste devolve proposta válida; pedido para inventar algo não declarado não entra no currículo.
  - Verif.: testes de parse e merge do `patch`, de fatos declarados e de corte das mensagens antigas.
  - Arquivos: `ai/prompts.ts`, `ai/parse.ts`, `ai/refineResume.ts` (novo), `types/cv.ts`.
  - Depende de: T4.

- [x] **T7 (M) Painel do chat.** Botão "Ajustar com IA" no currículo aberto; `Drawer` à direita com as mensagens; cada proposta aparece como antes/depois com "Aplicar" / "Descartar"; aplicar grava no histórico; fatos novos aparecem marcados, com a opção de adicionar também ao currículo base.
  - Aceite: ajuste aplicado aparece no formulário e no preview e pode ser desfeito pelo histórico.
  - Verif.: manual com chave real (ajustar o resumo, declarar uma habilidade nova); teclado e leitor de tela.
  - Arquivos: `ai/RefineChatDrawer.tsx` (novo), `App.tsx`, `AppHeader.tsx`, i18n.
  - Depende de: T5, T6.

- [x] **T8 (S) Atalho "Eu tenho isso".** Nas palavras que faltaram (resultado da adaptação e histórico), cada uma ganha "Eu tenho isso", que abre o chat com a mensagem pronta para completar ("Tenho experiência com X: …").
  - Aceite: a partir de uma lacuna da vaga, o usuário chega ao currículo ajustado sem digitar o contexto todo.
  - Verif.: manual a partir de uma adaptação com palavras faltando.
  - Arquivos: `ai/TailorResultView.tsx`, `cv-editor/HistoryDrawer.tsx`, `ai/RefineChatDrawer.tsx`.
  - Depende de: T7.

### Checkpoint 3
- [x] Verificação padrão ok; fluxo vaga → adaptação → lacuna → chat → aplicar conferido no navegador com IA simulada
- [x] Docs: `docs/ia-adaptacao-vaga.md`, `docs/componentes.md`, README
- [x] PR #14 `feature/ai-refine-chat` aberta, empilhada sobre a #13
- [x] Conferir as três etapas com chave real (usuário)
- [x] Revisão e merge de #12 → #13 → #14 (usuário)

## Pendências anotadas
- [x] Nome das cópias traduzidas acumula sufixos ("Nome (Português) (English)"): trocar o sufixo de idioma anterior em vez de somar (feito na #14)
- [x] Histórico de cópias feitas antes da #13 fica vazio (esperado; não há como reconstruir)
- [ ] Refatoração das funções que montam JSX dentro de componentes: [005-code-structure](../005-code-structure/spec.md)
- [ ] Preview com visualizador próprio (`pdfjs-dist`, já usado na importação) em vez do visualizador nativo do navegador: fundo claro (#F4F4F5) com sombra na folha, e a pílula de zoom e página (- 100% + | Pág 1/2) pedida antes. O fundo escuro atual vem do visualizador do Chrome dentro do iframe e não muda com CSS.
