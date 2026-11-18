# LIB-001: Setup de Autenticação (Supabase Auth)

> Spec da biblioteca — reutilizável em qualquer projeto com Supabase.
> Instanciar para o projeto: Aragorn copia para `docs/specs/`, adapta placeholders e executa.

---

## 1. Contexto e Motivação

Todo projeto com usuários precisa de autenticação segura desde o início. Configurar depois gera débito de segurança e migrações dolorosas. Esta spec entrega autenticação completa com Supabase Auth como base, incluindo proteção por RLS desde o primeiro usuário.

---

## 2. Business Drivers

- Usuários precisam ter identidade no sistema (login/logout)
- Dados de cada usuário devem ser isolados dos outros (segurança)
- Zero exposição de dados antes da autenticação estar ativa

---

## 3. Resultado Esperado (Outcome)

Após a entrega: um usuário consegue criar conta, fazer login, acessar apenas seus próprios dados, e fazer logout — com RLS bloqueando qualquer acesso cruzado no banco de dados.

---

## 4. Critérios de Aceite (Contrato Executável)

- [ ] DADO um visitante QUANDO acessa rota protegida ENTÃO é redirecionado para login
- [ ] DADO um email válido QUANDO faz signup ENTÃO recebe email de confirmação
- [ ] DADO credenciais corretas QUANDO faz login ENTÃO acessa o dashboard
- [ ] DADO credenciais incorretas QUANDO faz login ENTÃO recebe mensagem de erro clara (sem revelar se email existe)
- [ ] DADO um usuário logado QUANDO tenta acessar dados de outro usuário via URL ENTÃO recebe 403 ou resultado vazio
- [ ] DADO um usuário logado QUANDO faz logout ENTÃO sessão é destruída e não acessa mais rotas protegidas
- [ ] DADO a tabela `profiles` QUANDO consultada sem autenticação via API ENTÃO retorna vazio (RLS ativo)

---

## 5. Fora de Escopo

- OAuth (Google, GitHub) — spec separada se necessário
- Multi-tenancy / organizações
- Roles e permissões avançadas (admin, moderador) — spec separada
- 2FA

---

## 6. Architecture Characteristics Requeridas

| Característica | Requisito | Por quê |
|---------------|-----------|---------|
| Segurança | RLS em todas as tabelas de usuário | Dados isolados por usuário desde o dia 1 |
| Segurança | Tokens nunca expostos em logs ou URLs | Prevenção de session hijacking |
| Observabilidade | Log de falhas de autenticação | Detectar ataques de força bruta |

---

## 7. Design de Solução (High-Level)

- Supabase Auth gerencia sessão e tokens (não implementar custom)
- Middleware de rotas verifica sessão no servidor (SSR/API routes), não só no cliente
- Tabela `profiles` (dados do usuário além do email) separada de `auth.users` com FK
- RLS ativo desde a primeira migration — `auth.uid()` como base das policies
- Nunca armazenar token em localStorage — usar cookies httpOnly via Supabase SSR

ADR necessário? SIM — decisão de não implementar auth custom vs Supabase Auth

---

## 8. Decomposição em Tarefas

| # | Tarefa | Responsável | Depende de | Critério de "done" |
|---|--------|-------------|------------|-------------------|
| 1 | Criar migration `profiles` com RLS + policies SELECT/INSERT/UPDATE | Gimli | - | Migration roda sem erro; RLS ativo verificado via SDK |
| 2 | Configurar Supabase Auth (email/senha, confirmação habilitada) | Gimli | #1 | Signup e login funcionam no ambiente local |
| 3 | Implementar middleware de proteção de rotas | Gimli | #2 | Rota protegida redireciona não-autenticado |
| 4 | Implementar páginas de Login, Signup, Logout | Legolas | #2 | Formulários funcionais, feedback de erro ao usuário |
| 5 | Validar todos os critérios de aceite | Galadriel | #1, #2, #3, #4 | 7/7 critérios passando |
| 6 | Auditoria de segurança do fluxo auth | Faramir | #1, #2, #3, #4 | Sem vulnerabilidades 🔴 ou 🟠 |

---

## 9. Riscos e Mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|-------|--------------|---------|-----------|
| RLS bloqueando operações legítimas após ativação | Média | Alto | Testar com SDK autenticado antes de ativar em produção |
| Email de confirmação indo para spam | Alta | Médio | Configurar domínio de envio customizado no Supabase |

---

## 10. Registro de Execução

| # | Tarefa | Agente | Status | Observação |
|---|--------|--------|--------|-----------|
| 1 | Migration profiles + RLS | Gimli | ⬜ Pendente | - |
| 2 | Configurar Supabase Auth | Gimli | ⬜ Pendente | - |
| 3 | Middleware de rotas | Gimli | ⬜ Pendente | - |
| 4 | Páginas Login/Signup/Logout | Legolas | ⬜ Pendente | - |
| 5 | Validação critérios | Galadriel | ⬜ Pendente | - |
| 6 | Auditoria auth | Faramir | ⬜ Pendente | - |

**Status global:** ⬜ Pendente
