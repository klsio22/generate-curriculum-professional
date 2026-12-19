# Plano: pendências dos planos concluídos e documentação em inglês

Status: planejada, nada feito (tarefas P1 a P8 neste arquivo).

Anotado em 2026-12-19. Junta numa spec só o que sobrou das specs 001 a 007. Este rascunho está em português para revisão; quando a execução começar, o arquivo passa para inglês, como toda a documentação do projeto.

## Contexto

- As specs 001 a 006 estão concluídas, mas algumas tarefas feitas continuam com `[ ]`: T0 a T9 da 001 e itens dos `todo.md` da 001, da 002 e da 004.
- A 007 (organização por camadas) foi descartada: a estrutura de pastas já foi reorganizada e ela não é mais necessária.
- `index.html` tem `lang="en"` fixo e não acompanha o idioma escolhido no app.
- O preview do PDF usa o visualizador do navegador dentro de um iframe: fundo escuro e sem controle de zoom e página.
- As specs, o `specs/README.md`, o `HANDOFF.md` e o `docs/uso-de-ia.md` estão em português, e vários arquivos de `docs/` têm nome em português.

## Tarefas (branch sugerida: `chore/pending-items`)

### Arrumação das specs

- [x] **P1 (XS)** Título da 005 sem "Plano (futuro):".
- [ ] **P2 (S)** Marcar como feitas as tarefas concluídas da 001 (T0 a T9 e `todo.md`), da 002 e da 004 (`todo.md`), conferindo cada uma no código ou nos PRs. Tirar "Spec (próxima PR):" do título da 006.

### Pendências do app

- [ ] **P3 (XS)** `document.documentElement.lang` acompanha o idioma escolhido (inicial e ao trocar). Verif.: teste; trocar o idioma e conferir o atributo no navegador.
- [ ] **P4 (M)** Preview com visualizador próprio usando `pdfjs-dist` (já usado na importação): fundo claro (#F4F4F5), sombra na folha e pílula de zoom e página (- 100% + | Pág 1/2). Verif.: tsc, testes, comparar com o preview atual em captura de tela.
- [ ] **P5 (usuário)** Testar "Adaptar para vaga" e "Corrigir com a IA" do ATS com uma chave real do OpenRouter.

### Documentação em inglês

- [ ] **P6 (M)** Traduzir para inglês as specs 001 a 008 (`spec.md` e `todo.md`), o `specs/README.md`, o `specs/HANDOFF.md` e o `docs/uso-de-ia.md`.
- [ ] **P7 (S)** Renomear os arquivos de `docs/` com nome em português (`arquitetura.md`, `componentes.md`, `dependencias.md`, `ia-adaptacao-vaga.md`, `importar-pdf.md`, `uso-de-ia.md`) e corrigir os links. Depende da decisão abaixo.
- [ ] **P8 (XS)** Skill `open-pr`: descrição do PR em inglês. Depende da decisão abaixo.

## Decisões em aberto

- Renomear os arquivos de `docs/` (P7) ou só traduzir o conteúdo?
- A skill `open-pr` passa a pedir a descrição do PR em inglês (P8)? Os PRs antigos continuariam em português.

## Fora do escopo

- Organização por camadas (007, descartada).
- Padrões do repositório (`CONTRIBUTING.md`, templates, Dependabot, cobertura no CI): continuam em "Próximos passos" do handoff.
