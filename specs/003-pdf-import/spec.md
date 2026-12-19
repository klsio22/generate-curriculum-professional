# Plano: Importar currículo em PDF

Status: OK, concluída no [#10](https://github.com/klsio22/generate-curriculum-professional/pull/10). Tarefas em [todo.md](todo.md).

Branch: `feature/pdf-import` (a partir da `main`, depois do merge da #8). PR com título `feature/pdf-import`.

## Objetivo

O usuário sem backup sobe um currículo em PDF (o gerado por este app ou outro com texto selecionável). O app lê o texto no navegador, preenche os campos e cria um **currículo novo**, depois de uma tela de revisão. Nada sai do navegador; nenhuma IA nesta etapa.

## Decisões

- Extração com `pdfjs-dist`, carregado só quando o usuário importa (import dinâmico, chunk próprio).
- Leitor sem IA, por regras: títulos de seção conhecidos (PT/EN, com sinônimos comuns), e-mail, telefone, links (endereço real das anotações do PDF), datas, tamanho da fonte para separar título de item e texto, espaço entre linhas para juntar linhas quebradas.
- PDFs deste app têm layout conhecido: é o caso principal, coberto por teste de ida e volta (gerar com `CVDocument` → ler → comparar).
- Outros layouts: melhor esforço; o que não for reconhecido aparece na revisão como "texto não importado".
- PDF sem texto (escaneado): mensagem clara, sem OCR.
- Entrada no menu Backup: "Importar currículo em PDF".
- Importação com IA para outros layouts: fora desta PR.

## Módulos

- `src/features/pdf-import/extractPdf.ts`: PDF → linhas `{ text, fontSize, gap, page }` + links `{ url, text }`.
- `src/features/pdf-import/loadPdf.ts`: carrega o pdf.js com o worker do Vite (só no navegador).
- `src/features/pdf-import/parseResume.ts`: linhas → `CVData` + resumo do que foi achado + linhas não reconhecidas. Puro, testado.
- `src/features/pdf-import/ImportPdfModal.tsx`: revisão e confirmação.
- `BackupMenu`, `App`, i18n, docs.

## Critérios de aceite

- PDF gerado pelo app volta com nome, cargo, contato, links (com nomes), perfil, experiências, formação, projetos, competências, idiomas, soft skills, competências interpessoais e referências.
- O currículo importado é novo; nenhum existente é alterado.
- PDF sem texto ou arquivo que não é PDF mostra erro compreensível.
- `tsc`, lint, testes e build passam em cada commit; verificado no navegador.
