# Plano: componentizar a interface com Ant Design

Status: OK, concluída no [#8](https://github.com/klsio22/generate-curriculum-professional/pull/8). Tarefas em [todo.md](todo.md).

## Visão geral

Hoje cada tela monta `<button>`, `<input>`, `<label>`, `<select>` e `<textarea>` na mão, copiando as mesmas classes do Tailwind:

| Arquivo | Linhas | `<button>` | `<input>` | `<label>` | `<select>` | `<textarea>` |
|---|---|---|---|---|---|---|
| `cv-editor/CVForm.tsx` | 570 | 8 | 27 | 35 | 0 | 8 |
| `ai/AISettingsModal.tsx` | 460 | 6 | 6 | 7 | 1 | 0 |
| `ai/TailorJobModal.tsx` | 396 | 9 | 0 | 3 | 2 | 1 |
| `cv-editor/Sidebar.tsx` | 181 | 8 | 0 | 0 | 0 | 0 |
| outros (header, backup, modal, notice...) | | 15 | 3 | 2 | 0 | 0 |

Só no `CVForm`, a mesma classe de campo aparece 27 vezes, e há constantes repetidas em arquivos diferentes (`inputClass`, `fieldClass`, `primaryButton`, `secondaryButton`, `confirmClass`, `itemClass`).

Objetivo: usar o **Ant Design 6** (`antd@6.7.1`, compatível com React 19) para botões, campos, rótulos, modais e avisos, e manter o Tailwind só para layout (grades, espaçamentos, cabeçalho, prévia do PDF).

## Por que Ant Design (e o que custa)

Ganhos:
- `Form.Item` liga rótulo, dica, erro e `aria-*` sozinho.
- `Select` com busca e lista virtual: troca o `ModelPicker` feito à mão (478 modelos), com `optionRender` para mostrar nome, "Grátis" e contexto.
- `Input.Password` traz o botão de mostrar/esconder a chave; `Modal` já tem foco preso, Escape e retorno de foco; `App.useApp().message` substitui o `Notice`; `Alert`, `Tag`, `Dropdown`, `Popconfirm` substituem avisos, selos, menu de backup e confirmações.
- Locale pt-BR / en do próprio antd, trocado junto com o i18n.

Custos (medidos na tarefa A1 antes de seguir):
- **Tamanho do app:** antd acrescenta peso ao bundle principal (estimativa: algumas centenas de KB antes do gzip, só com os componentes usados). Hoje o bundle principal é pequeno e o PDF fica num chunk separado de 1,2 MB.
- **Visual muda:** o app passa a ter a cara do antd. O tema (`ConfigProvider`) usa o índigo atual (`#4f46e5`) como cor primária e o mesmo raio de borda, para ficar próximo.
- **Convivência com o Tailwind 4:** o Tailwind usa `@layer`; os estilos do antd, sem camada, venceriam as classes utilitárias. Solução: `StyleProvider layer` do antd e a ordem `@layer theme, base, antd, components, utilities;` no `index.css`.
- **react-hook-form:** os campos do antd não expõem o `<input>` nativo pelo `ref` como o `register()` espera. O `CVForm` passa a usar `Controller` por meio de um componente auxiliar, sem trocar de biblioteca de formulário (o autosave depende do RHF).

## Decisões de arquitetura

- **Dependências:** `antd` e `@ant-design/cssinjs` (para o `StyleProvider`). Remover o `daisyui`: está instalado, mas nenhum componente usa as classes dele.
- **Provedor único** em `src/app/AntdProvider.tsx`: `StyleProvider layer`, `ConfigProvider` (tema + locale pelo idioma do i18n) e `<App>` do antd (para `message` e `modal`).
- **Componentes do projeto sobre o antd**, em `src/shared/components/`, só onde há repetição real:
  - `FormField` (`Form.Item` + `Controller` do RHF): `<FormField name="email" label={t('form.email')} control={control} />`, com `as="textarea"` quando precisar. Chama o autosave no `onBlur`, como hoje.
  - `RepeatableItem` + `AddItemButton` (cv-editor): cartão (`Card`) com botão remover, para formação, experiência, projetos e referências.
- **Modal:** o `Modal` próprio é substituído pelo do antd. As confirmações (`confirmVariant="danger"`) viram `modal.confirm` ou `Popconfirm`.
- **Regra de lint:** `no-restricted-syntax` (nativa do ESLint) proíbe `<button>`, `<input>`, `<select>`, `<textarea>` e `<label>` crus em `src/app/` e `src/features/` (exceto `features/pdf/`), apontando para o antd.
- **Testes:** os testes atuais de lógica continuam. Fluxos de tela conferidos no navegador com Playwright, como nas tarefas anteriores.

## Tarefas

### Fase 1: base (alto risco primeiro)
- **A1 (M) — Instalar e configurar o antd.** `antd`, `@ant-design/cssinjs`, `AntdProvider`, camadas CSS, tema índigo, locale pt-BR/en, remover `daisyui`. Prova de conceito: trocar os 3 botões do `AppHeader`. Aceite: classes do Tailwind continuam valendo em cima do antd; troca de idioma muda o locale do antd; tamanho do bundle medido e relatado. Verif.: build, captura de tela.
- **A2 (S) — `FormField` com react-hook-form.** Aceite: digitar, trocar de currículo (`reset`) e o autosave no `onBlur` funcionam igual hoje. Verif.: Playwright: editar campo → trocar de currículo → voltar → valor salvo.

**Checkpoint 1:** você vê o visual e o tamanho do bundle e decide se segue com o antd. Se não gostar, o plano B são componentes próprios com Tailwind (plano anterior).

### Fase 2: migrar telas (uma por tarefa, sem mudar comportamento)
- **A3 (M) — Configurar IA:** `Form`, `Select` de provedor, `Input.Password`, `Select` de modelos com busca e `optionRender` (substitui o `ModelPicker`), `Checkbox` "só gratuitos", `Alert` para privacidade e aviso da chave, botões.
- **A4 (M) — Adaptar para vaga:** `Steps` para as etapas, `Select`, `Input.TextArea` com contador, `Tag` de prioridade, `Alert`, `Table` de cobertura, `Collapse` para o antes/depois.
- **A5 (M) — `CVForm`, dados pessoais, objetivo e habilidades** com `FormField`.
- **A6 (M) — `CVForm`, listas** com `RepeatableItem` e `AddItemButton`. Meta: `CVForm` com menos da metade das 570 linhas.
- **A7 (M) — Restante:** `Sidebar` com `Menu` ou `List` (corrige o botão dentro de botão), `BackupMenu` com `Dropdown`, `RestoreBackupModal` e confirmações com o `Modal` do antd, `Notice` → `message`, `LanguageSelector` com `Segmented`, título do documento. Remover `Modal.tsx` e `Notice.tsx` próprios.

**Checkpoint 2:** fluxo completo no navegador (editar, trocar de currículo, PDF, backup, configurar IA, adaptar para vaga), incluindo só teclado; capturas antes/depois.

### Fase 3: manter
- **A8 (XS) — Lint e documentação.** Regra `no-restricted-syntax`; `docs/componentes.md` e `docs/dependencias.md` atualizados.

**Checkpoint final:** testes, lint, build, Definition of Done; você revisa e decide o commit (`/commit`).

## Git

- Mudança separada da IA. Depois que você fizer `/commit` das mudanças atuais (proxy local, lista de modelos, avisos da chave), criar `refactor/antd-components` a partir de `feature/ai-job-tailoring` e abrir uma PR própria, empilhada como a #7.
- Nada de commit sem `/commit`.

## Riscos e mitigações

| Risco | Impacto | Mitigação |
|---|---|---|
| Tailwind e antd brigando por estilo | Alto | Camadas CSS na A1, testadas antes de migrar qualquer tela. |
| RHF perder valores ou o autosave | Alto | `FormField` com `Controller` testado na A2 antes do `CVForm`. |
| Bundle bem maior | Médio | Medido na A1; você decide no checkpoint 1. |
| Visual muito diferente do atual | Médio | Tema com as cores atuais; capturas no checkpoint 1. |
| Perder acessibilidade que já foi feita (foco do modal, regiões `role=status`) | Médio | Conferir com teclado e leitor de tela no checkpoint 2; o antd cobre foco e Escape no `Modal`, e o `message` usa região viva. |

## Perguntas em aberto

- Ok trocar o visual atual pelo do antd (com as cores do app), ou quer o antd o mais "escondido" possível?
