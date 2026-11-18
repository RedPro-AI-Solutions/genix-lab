# LIB-002: Setup de Observabilidade Base

> Spec da biblioteca — reutilizável em qualquer projeto antes de ir a produção.
> Instanciar para o projeto: Aragorn copia para `docs/specs/`, adapta placeholders e executa.

---

## 1. Contexto e Motivação

Sistema que vai para produção sem observabilidade é sistema que vai para produção cego. Quando algo quebrar (e vai), sem logs estruturados e métricas você está voando no escuro. Esta spec entrega o mínimo de observabilidade para que Genix Lab possa diagnosticar qualquer problema em produção em menos de 5 minutos.

---

## 2. Business Drivers

- Detectar erros em produção antes que o usuário reporte
- Diagnosticar incidentes com dados, não com achismo
- Medir se o sistema está saudável (uptime, latência, erros)

---

## 3. Resultado Esperado (Outcome)

Após a entrega: qualquer erro em produção gera log estruturado com correlation ID; Sauron consegue rastrear uma requisição do início ao fim; alertas disparam quando erros aumentam acima do limiar.

---

## 4. Critérios de Aceite (Contrato Executável)

- [ ] DADO qualquer requisição HTTP QUANDO processada ENTÃO gera log com: timestamp, correlation_id, método, path, status_code, duração_ms
- [ ] DADO um erro não tratado QUANDO ocorre ENTÃO log contém: correlation_id, stack trace, contexto do usuário (sem dados sensíveis)
- [ ] DADO correlation_id de uma requisição QUANDO buscado nos logs ENTÃO todos os logs relacionados aparecem
- [ ] DADO 5+ erros 5xx em 1 minuto QUANDO detectado ENTÃO alerta é disparado
- [ ] DADO um health check endpoint `GET /health` QUANDO chamado ENTÃO retorna `{ status: "ok", uptime: N, version: "X.Y.Z" }`
- [ ] DADO dados sensíveis (senha, token, CPF) QUANDO presentes no contexto ENTÃO NÃO aparecem nos logs

---

## 5. Fora de Escopo

- APM avançado (traces distribuídos, flame graphs)
- Dashboard visual (Grafana, Datadog) — fase 2
- Logs de auditoria de negócio (quem fez o quê) — spec separada

---

## 6. Architecture Characteristics Requeridas

| Característica | Requisito | Por quê |
|---------------|-----------|---------|
| Observabilidade | Correlation ID em 100% dos logs | Rastreabilidade de requisição ponta-a-ponta |
| Segurança | Zero dados sensíveis em logs | LGPD + prevenção de vazamento |
| Performance | Logging assíncrono | Não adicionar latência no caminho crítico |

---

## 7. Design de Solução (High-Level)

- Correlation ID gerado no middleware de entrada (UUID v4), propagado em headers e contexto
- Logger estruturado (JSON) — usar `pino` (Node) ou equivalente da stack
- Log levels: ERROR (exceções), WARN (degradação), INFO (eventos de negócio), DEBUG (só em dev)
- Health check endpoint sem autenticação, com info de versão e uptime
- Sanitizer de dados sensíveis no logger (lista de campos proibidos: password, token, cpf, etc)

ADR necessário? SIM se stack de logging for diferente do padrão da linguagem

---

## 8. Decomposição em Tarefas

| # | Tarefa | Responsável | Depende de | Critério de "done" |
|---|--------|-------------|------------|-------------------|
| 1 | Instalar e configurar logger estruturado (pino ou equivalente) | Gimli | - | Logger emite JSON com campos padrão |
| 2 | Middleware de correlation ID (geração + propagação) | Gimli | #1 | Toda requisição tem correlation_id nos logs |
| 3 | Sanitizer de dados sensíveis | Gimli | #1 | Campos proibidos não aparecem em logs |
| 4 | Health check endpoint `GET /health` | Gimli | - | Retorna status, uptime, version |
| 5 | Alerta de erro (threshold 5xx) | Sauron | #1, #2 | Alerta configurado no sistema de monitoramento |
| 6 | Validar critérios de aceite | Galadriel | #1, #2, #3, #4, #5 | 6/6 passando |

---

## 9. Riscos e Mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|-------|--------------|---------|-----------|
| Dados sensíveis escapando no log de erro (stack trace com body) | Alta | Alto | Sanitizer aplicado antes de qualquer log, não depois |
| Volume de logs alto em prod gerando custo | Média | Médio | Log INFO só para eventos de negócio, não por request |

---

## 10. Registro de Execução

| # | Tarefa | Agente | Status | Observação |
|---|--------|--------|--------|-----------|
| 1 | Logger estruturado | Gimli | ⬜ Pendente | - |
| 2 | Correlation ID middleware | Gimli | ⬜ Pendente | - |
| 3 | Sanitizer | Gimli | ⬜ Pendente | - |
| 4 | Health check | Gimli | ⬜ Pendente | - |
| 5 | Alerta threshold | Sauron | ⬜ Pendente | - |
| 6 | Validação | Galadriel | ⬜ Pendente | - |

**Status global:** ⬜ Pendente
