# LIB-003: Setup de Testes Base (Vitest + Playwright)

> Spec da biblioteca — reutilizável em projetos sem suíte de testes.
> Instanciar para o projeto: Aragorn copia para `docs/specs/`, adapta placeholders e executa.

---

## 1. Contexto e Motivação

Sem testes, cada deploy é uma roleta russa. Esta spec instala a infraestrutura mínima de testes que permite à Galadriel executar os critérios de aceite de todas as specs futuras automaticamente — e impede que features novas quebrem o que já funcionava.

---

## 2. Business Drivers

- Detectar regressões antes de chegarem ao usuário
- Permitir deploys com confiança (CI não deixa passar código quebrado)
- Cada spec futura já tem onde rodar seus critérios de aceite

---

## 3. Resultado Esperado (Outcome)

Após a entrega: `npm run test` roda testes unitários; `npm run test:e2e` roda testes de integração no browser; CI falha automaticamente se qualquer teste quebrar.

---

## 4. Critérios de Aceite (Contrato Executável)

- [ ] DADO o comando `npm run test` QUANDO executado ENTÃO roda testes unitários e retorna sucesso
- [ ] DADO o comando `npm run test:e2e` QUANDO executado ENTÃO abre browser e roda testes de integração
- [ ] DADO um teste falhando QUANDO CI roda ENTÃO pipeline falha e deploy é bloqueado
- [ ] DADO um teste de exemplo de unidade QUANDO escrito ENTÃO passa no `npm run test`
- [ ] DADO um teste de exemplo E2E (ex: visitar home e ver título) QUANDO escrito ENTÃO passa no `npm run test:e2e`
- [ ] DADO código novo commitado QUANDO PR aberto ENTÃO CI roda testes automaticamente

---

## 5. Fora de Escopo

- Cobertura de código acima de 0% (isso é meta, não setup)
- Testes de performance / carga
- Testes de acessibilidade automatizados (spec separada)

---

## 6. Architecture Characteristics Requeridas

| Característica | Requisito | Por quê |
|---------------|-----------|---------|
| Testabilidade | Testes isolados, sem dependências externas em unitários | Testes rápidos e determinísticos |
| Deployability | CI roda testes em cada PR | Previne regressão em produção |

---

## 7. Design de Solução (High-Level)

- **Unitários:** Vitest (compatível com Vite, muito mais rápido que Jest)
- **E2E:** Playwright (suporte a Chromium, Firefox, WebKit; screenshot on failure)
- **CI:** GitHub Actions — job `test` roda antes de qualquer deploy
- Arquivo de exemplo em cada suíte para validar que a infraestrutura funciona

ADR necessário? Apenas se a stack for diferente (ex: projeto não usa Vite)

---

## 8. Decomposição em Tarefas

| # | Tarefa | Responsável | Depende de | Critério de "done" |
|---|--------|-------------|------------|-------------------|
| 1 | Instalar e configurar Vitest | Galadriel | - | `npm run test` passa com teste de exemplo |
| 2 | Instalar e configurar Playwright | Galadriel | - | `npm run test:e2e` passa com teste de exemplo |
| 3 | Criar GitHub Actions job de testes | Tom Bombadil | #1, #2 | CI roda e passa em PR de teste |
| 4 | Validar bloqueio de CI em falha | Galadriel | #1, #2, #3 | PR com teste falhando não pode ser mergeado |

---

## 9. Riscos e Mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|-------|--------------|---------|-----------|
| Playwright lento em CI (download de browsers) | Alta | Médio | Cache de browsers no GitHub Actions |
| Testes E2E flaky (dependentes de timing) | Média | Médio | Playwright tem retry automático; evitar `sleep`, usar `waitFor` |

---

## 10. Registro de Execução

| # | Tarefa | Agente | Status | Observação |
|---|--------|--------|--------|-----------|
| 1 | Vitest | Galadriel | ⬜ Pendente | - |
| 2 | Playwright | Galadriel | ⬜ Pendente | - |
| 3 | GitHub Actions | Tom Bombadil | ⬜ Pendente | - |
| 4 | Validação bloqueio | Galadriel | ⬜ Pendente | - |

**Status global:** ⬜ Pendente
