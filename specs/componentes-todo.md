# Todo: componentizar a interface com Ant Design

Plano: `specs/componentes-plan.md`

## Fase 1: base
- [x] A1 (M) Instalar e configurar antd (provider, camadas CSS, tema, locale, remover daisyUI) + botões do header como prova
- [x] A2 (S) `FormField` (Form.Item + Controller do RHF), autosave e troca de currículo

### Checkpoint 1
- [x] Usuário aprova visual e tamanho do bundle (senão: plano B, componentes próprios com Tailwind)

## Fase 2: migrar telas
- [x] A3 (M) Configurar IA (Select de modelos com busca substitui o ModelPicker)
- [x] A4 (M) Adaptar para vaga
- [x] A5 (M) CVForm: dados pessoais, objetivo, habilidades
- [x] A6 (M) CVForm: listas
- [x] A7 (M) Sidebar, backup, confirmações, message, idioma; remover Modal.tsx e Notice.tsx

### Checkpoint 2
- [x] Fluxo completo no navegador, só teclado incluso
- [x] Capturas antes/depois

## Fase 3: manter
- [x] A8 (XS) Regra `no-restricted-syntax` + docs

### Checkpoint final
- [x] Testes, lint, build, Definition of Done
- [ ] Usuário revisa e faz o commit (`/commit`)

## Notas da implementação (2026-11-18)

- Branch `refactor/antd-components`, a partir de `feature/ai-job-tailoring`.
- Checkpoint 1 pulado: o usuário pediu para migrar todos os componentes de uma vez.
- Hover dos botões mais escuro e texto 500 (pedido do usuário); PT/EN selecionado com fundo índigo.
- Bundle: antd ~354 KB gzip em chunk próprio (`antd`). Possível melhoria: carregar as janelas de IA sob demanda (React.lazy).
- Pendente antigo: o botão de abrir a lista cobre o começo do título no cabeçalho.
