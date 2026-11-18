# LIB-004: Setup de CI/CD (GitHub Actions)

> Spec da biblioteca — reutilizável em projetos sem pipeline automatizado.
> Instanciar para o projeto: Aragorn copia para `docs/specs/`, adapta placeholders e executa.

---

## 1. Contexto e Motivação

Deploy manual é deploy arriscado: esquece um passo, roda na máquina errada, sem revisão. Pipeline automatizado garante que todo código que chega à produção passou por lint, testes e aprovação. Esta spec cria o pipeline mínimo que Tom Bombadil precisa para operar com segurança.

---

## 2. Business Drivers

- Nenhum código quebrado chega à produção sem ser detectado primeiro
- Deploys reproduzíveis — mesmo resultado em qualquer máquina
- Reduzir tempo de feedback de "quebrou em produção" para "quebrou no CI"

---

## 3. Resultado Esperado (Outcome)

Após a entrega: todo PR passa por lint + testes automaticamente. Merge na branch de produção dispara deploy automático. Push direto na branch de produção é bloqueado.

---

## 4. Critérios de Aceite (Contrato Executável)

- [ ] DADO um PR aberto QUANDO CI roda ENTÃO executa lint + testes e reporta status no PR
- [ ] DADO lint ou teste falhando QUANDO CI roda ENTÃO PR fica bloqueado para merge
- [ ] DADO merge na branch de produção QUANDO ocorre ENTÃO deploy é disparado automaticamente
- [ ] DADO push direto na branch de produção QUANDO tentado ENTÃO é rejeitado (branch protection)
- [ ] DADO um deploy com falha QUANDO ocorre ENTÃO notificação é enviada e versão anterior permanece ativa
- [ ] DADO secrets necessários para deploy QUANDO usados no CI ENTÃO estão em GitHub Secrets, nunca hardcoded

---

## 5. Fora de Escopo

- Múltiplos ambientes (staging separado de produção) — spec separada
- Deploy canário ou blue-green
- Rollback automatizado (Radagast cuida disso)

---

## 6. Architecture Characteristics Requeridas

| Característica | Requisito | Por quê |
|---------------|-----------|---------|
| Deployability | Deploy automático em merge para produção | Reduzir fricção e erro humano |
| Segurança | Secrets apenas em GitHub Secrets | Prevenção de leak de credenciais |
| Confiabilidade | Falha no deploy não derruba versão atual | Zero downtime em erro de deploy |

---

## 7. Design de Solução (High-Level)

Dois workflows GitHub Actions:
1. **`ci.yml`** — dispara em PRs: lint → test → build (valida que o código funciona)
2. **`deploy.yml`** — dispara em push/merge para branch de produção: build → deploy

Branch protection rules:
- Require status checks (CI) before merging
- Require at least 1 approval (se time > 1 pessoa)
- No direct push to production branch

ADR necessário? Se deploy target não for Vercel/Netlify (ex: Coolify via SSH exige steps diferentes)

---

## 8. Decomposição em Tarefas

| # | Tarefa | Responsável | Depende de | Critério de "done" |
|---|--------|-------------|------------|-------------------|
| 1 | Criar `.github/workflows/ci.yml` (lint + test) | Tom Bombadil | - | CI passa em PR de exemplo |
| 2 | Criar `.github/workflows/deploy.yml` | Tom Bombadil | #1 | Deploy dispara em merge para produção |
| 3 | Configurar branch protection rules | Tom Bombadil | #1 | Push direto bloqueado; PR exige CI verde |
| 4 | Configurar GitHub Secrets para deploy | Tom Bombadil | - | Secrets presentes; nenhum hardcoded no workflow |
| 5 | Validar critérios de aceite | Galadriel | #1, #2, #3, #4 | 6/6 passando |

---

## 9. Riscos e Mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|-------|--------------|---------|-----------|
| Deploy falha e derruba produção | Baixa | Alto | `--no-wait` ou health check pós-deploy com rollback |
| Secrets expiram sem avisar | Média | Alto | Sauron monitora data de expiração dos tokens |

---

## 10. Registro de Execução

| # | Tarefa | Agente | Status | Observação |
|---|--------|--------|--------|-----------|
| 1 | ci.yml | Tom Bombadil | ⬜ Pendente | - |
| 2 | deploy.yml | Tom Bombadil | ⬜ Pendente | - |
| 3 | Branch protection | Tom Bombadil | ⬜ Pendente | - |
| 4 | GitHub Secrets | Tom Bombadil | ⬜ Pendente | - |
| 5 | Validação | Galadriel | ⬜ Pendente | - |

**Status global:** ⬜ Pendente
