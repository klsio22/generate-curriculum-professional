# Plano (futuro): funções que montam JSX dentro dos componentes

Status: OK, concluída em commits direto na `main` (`1f0f64a`, `cb8a043`, `a1e8b8f`).

Anotado em 2026-11-18, a pedido do usuário, para ver mais à frente. Nada foi mudado ainda.

## Contexto

Alguns componentes definem, dentro do próprio corpo, funções que montam JSX (`renderDescription`, `field`, `itemGrid`...). Funcionam, mas:

- são recriadas a cada renderização e não aparecem como componentes no React DevTools;
- misturam regra (interpretar texto, escolher campos) com desenho, e a regra só é testada indiretamente;
- crescem junto com o componente (`CVDocument.tsx` tem 294 linhas, `TailorJobModal.tsx` 400).

## Onde acontece

| Arquivo | Função | O que fazer |
|---|---|---|
| `src/features/pdf/CVDocument.tsx` (`renderDescription`, chamada 3 vezes) | Interpreta o texto (linha terminada em `:` vira subtítulo, as seguintes viram itens) e desenha | **Prioridade.** Separar em `parseDescription(text)` puro (em `textUtils.ts`, com testes) que devolve blocos `{ kind: 'subheading' \| 'item' \| 'paragraph', text }`, e um componente `<Description text />` no nível do módulo |
| `src/features/cv-editor/CVForm.tsx` (`field`, `itemGrid`) | Só repassam `control`, `t` e `onSave` | Virar componentes (`<SpecField>`, `<ItemGrid>`) que recebem esses valores por props |
| `src/features/backup/BackupMenu.tsx` (`itemLabel`) | Não usa nada do componente | Mover para fora do componente |
| `TranslateModal.tsx` (`renderFooter`), `TailorJobModal.tsx` (`footers`), `ModelCombobox.tsx` (`emptyContent`) | Dependem do estado do componente | Aceitável como está; revisar só se os componentes crescerem |

Fora da conta: `menuItemsFor` (Sidebar) e `columns` (TailorResultView) são configuração no formato que o antd pede.

## Achado no `renderDescription`

Os ramos "item dentro de subtítulo" e "parágrafo" usam o mesmo estilo (`styles.bulletItem`). O recuo que `docs/componentes.md` descreve ("lines after it are indented items") não acontece no PDF, e o estado `isInsideSubheading` não muda nada visualmente. Na refatoração, decidir com o usuário: criar um estilo de item recuado (com marcador?) ou simplificar a regra e a documentação.

## Tarefas (branch sugerida: `refactor/pdf-description`)

- [x] **R1 (S)** `parseDescription` puro + testes (subtítulo, itens até a linha vazia, parágrafos, linhas em branco, espaços).
- [x] **R2 (S)** `<Description>` no `CVDocument`, usando `parseDescription`; decidir o estilo do item recuado. Verif.: teste de ida e volta do PDF (`roundTrip.test.tsx`) continua passando; comparar o PDF antes/depois.
- [x] **R3 (S)** `CVForm`: `field` e `itemGrid` como componentes. Verif.: formulário igual em captura de tela; salvamento ao sair do campo continua funcionando.
- [x] **R4 (XS)** `BackupMenu`: `itemLabel` fora do componente.
- [x] Docs: `docs/componentes.md` (CVDocument e CVForm).
