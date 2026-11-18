# LIB-005: Hardening de Segurança Pré-Deploy

> Spec da biblioteca — executar antes de qualquer deploy para produção.
> Instanciar para o projeto: Aragorn copia para `docs/specs/`, adapta placeholders e executa.

---

## 1. Contexto e Motivação

Antes de expor qualquer sistema à internet, Faramir conduz uma auditoria focada nos vetores de ataque mais comuns. Esta spec garante que o sistema passe pelos checks mínimos de segurança antes de encontrar usuários reais.

---

## 2. Business Drivers

- Proteger dados dos usuários (LGPD)
- Evitar incidentes de segurança que paralisam o negócio
- Demonstrar postura de segurança para clientes e parceiros

---

## 3. Resultado Esperado (Outcome)

Após a entrega: nenhuma vulnerabilidade crítica ou alta presente. Headers HTTP de segurança configurados. RLS ativo em todas as tabelas com dado de usuário. Nenhum secret exposto no código.

---

## 4. Critérios de Aceite (Contrato Executável)

- [ ] DADO qualquer rota autenticada QUANDO acessada sem token ENTÃO retorna 401 (não 200 com dados vazios)
- [ ] DADO um usuário autenticado QUANDO tenta acessar dados de outro usuário ENTÃO recebe 403 ou resultado vazio (RLS)
- [ ] DADO a resposta HTTP de qualquer endpoint QUANDO inspecionada ENTÃO contém headers: `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`
- [ ] DADO o código-fonte inteiro QUANDO varrido ENTÃO nenhum secret/token hardcoded encontrado
- [ ] DADO dependências do projeto QUANDO auditadas ENTÃO nenhuma com CVE crítico ou alto conhecido
- [ ] DADO formulário de input QUANDO recebe `<script>alert(1)</script>` ENTÃO não executa (XSS bloqueado)
- [ ] DADO `.gitignore` QUANDO verificado ENTÃO `.env*`, estão ignorados

---

## 5. Fora de Escopo

- Pentest de infraestrutura (redes, servidores)
- Auditoria de código de terceiros
- OWASP Top 10 completo (essa spec cobre os itens mais críticos para o contexto)

---

## 6. Architecture Characteristics Requeridas

| Característica | Requisito | Por quê |
|---------------|-----------|---------|
| Segurança | Least privilege em todas as operações | Dano mínimo se uma conta for comprometida |
| Segurança | Zero trust — validação no servidor, não só no cliente | Cliente não é confiável |

---

## 7. Design de Solução (High-Level)

Faramir executa em 3 faixas:
1. **Código:** scan por secrets, análise de SQL injection, XSS, IDOR
2. **Banco:** verificação de RLS em todas as tabelas com dado de usuário
3. **HTTP:** verificação de headers e CORS

Para cada item encontrado: classificar por severidade (🔴/🟠/🟡/🟢) e propor correção antes de prosseguir.

ADR necessário? Não — é auditoria, não decisão arquitetural.

---

## 8. Decomposição em Tarefas

| # | Tarefa | Responsável | Depende de | Critério de "done" |
|---|--------|-------------|------------|-------------------|
| 1 | Scan de secrets no código (`git-secrets` ou grep de padrões) | Faramir | - | Zero secrets hardcoded encontrados |
| 2 | Auditoria de dependências (`npm audit`) | Faramir | - | Zero CVEs críticos/altos |
| 3 | Verificação de RLS em todas as tabelas | Faramir + Gimli | - | 100% das tabelas com dado de usuário têm RLS |
| 4 | Configurar headers HTTP de segurança | Gimli | - | Headers presentes em todas as respostas |
| 5 | Teste de XSS nos inputs principais | Faramir | - | Nenhum input executa script injetado |
| 6 | Verificar CORS e rotas sem autenticação | Faramir | - | CORS restrito; zero rotas sensíveis públicas |
| 7 | Validar todos os critérios de aceite | Galadriel | #1-#6 | 7/7 passando |

---

## 9. Riscos e Mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|-------|--------------|---------|-----------|
| RLS bloqueando operações legítimas de admin | Média | Alto | Policy separada para service_role; documentar no ADR |
| Headers quebrando integração com iframe de terceiro | Baixa | Médio | X-Frame-Options: SAMEORIGIN (não DENY) |

---

## 10. Registro de Execução

| # | Tarefa | Agente | Status | Observação |
|---|--------|--------|--------|-----------|
| 1 | Scan secrets | Faramir | ⬜ Pendente | - |
| 2 | npm audit | Faramir | ⬜ Pendente | - |
| 3 | RLS verification | Faramir + Gimli | ⬜ Pendente | - |
| 4 | Headers HTTP | Gimli | ⬜ Pendente | - |
| 5 | XSS tests | Faramir | ⬜ Pendente | - |
| 6 | CORS + rotas | Faramir | ⬜ Pendente | - |
| 7 | Validação | Galadriel | ⬜ Pendente | - |

**Status global:** ⬜ Pendente
