# TODO — Adaptar currículo para vaga com IA

Plano completo: [spec.md](spec.md). Branch: `feature/ai-job-tailoring` (PR empilhado sobre `chore/update-dependencies`, PR #6).

## Fase 1 — Fundação
- [x] T0 (M) Reorganizar src/ por funcionalidade: só main.tsx na raiz; app/, features/ (cv-editor, pdf, backup, ai), shared/, styles/, types/; alias @/; remover assets/react.svg; atualizar README e docs (commit próprio, sem mudar comportamento)
- [x] T1 (XS) Vitest: devDependency, script `test`, teste trivial passando
- [x] T2 (M) Cliente de IA + configurações: types, client, useAISettings, AISettingsModal, Modal (footer/size/a11y), botão no header, i18n; "Testar conexão" com OpenRouter

### Checkpoint 1
- [x] `npm test`, `npm run lint`, `npm run build` ok
- [~] Conexão real com OpenRouter: CORS e erro de chave inválida verificados no navegador; falta testar com chave real (usuário)
- [ ] Revisão com o usuário

## Fase 2 — Fluxo principal
- [x] T3 (M) Análise da vaga: prompt, extractJSON/parseJobAnalysis (+ retry), TailorJobModal etapa 1
- [x] T4 (M) Currículo adaptado: prompt, mergeTailoredCV (travas anti-invenção), addCV, campo meta, etapa 2

### Checkpoint 2
- [x] Fluxo vaga → currículo novo → PDF funcionando; base intacto (com API simulada no navegador)
- [ ] Revisão com o usuário

## Fase 3 — Qualidade do resultado
- [x] T5 (S) Cobertura de palavras-chave (features/ai/keywords.ts + painel)
- [x] T6 (S) Metadados do PDF + nome do arquivo
- [x] T7 (S) Revisão antes/depois por seção
- [x] T8 (S) Docs (docs/ia-adaptacao-vaga.md, README, textos en)
- [x] T9 (M) Backup claro: "Salvar backup"/"Restaurar backup" em menu explicativo; restaurar com prévia + opção "Adicionar" (padrão) ou "Substituir tudo"; feedback acessível no lugar de alert(); features/backup/backup.ts + testes; docs/import-export-json.md (independente da IA, pode ser feita depois da T2)

### Checkpoint final
- [ ] Critérios de aceite + Definition of Done (.claude/references/definition-of-done.md)
- [ ] Abrir PR de `feature/ai-job-tailoring`

## Pendências encontradas
- [ ] Testar o fluxo completo com uma chave real do OpenRouter (usuário)
- [x] Sidebar: botão dentro de botão na lista de currículos (HTML inválido, problema de acessibilidade; já existia)
- [x] `npm audit`: alerta novo no picomatch (dependência de Vite/ESLint, só desenvolvimento), sem versão corrigida ainda
- [ ] `index.html` com `lang="en"` fixo; deveria acompanhar o idioma escolhido
