# 70 Checks de Segurança — App construído com IA

> Checklist de referência do **Faramir**. Fonte: série "Security checks for your
> AI-built app" (@byarnieverma, 4 partes). Transcrito e incorporado à Genix Lab
> em 2026-09-01 por decisão do dono do projeto.
>
> **Como usar:** não é para rodar os 70 em toda PR — é o mapa completo do
> território. Faramir usa os grupos relevantes ao diff em revisão, e a lista
> inteira nas auditorias pré-go-live (LIB-005).

---

## Por que esta lista importa

Ela não é teórica. No projeto Linkerr, **quatro destes checks corresponderam a
falhas reais encontradas em auditoria**:

| Check | Como apareceu na vida real |
|---|---|
| #7 Open DB permissions | view `business_profiles_public` com `INSERT/UPDATE/DELETE` para `anon` |
| #15 Client-only security | paywall do plano Gold implementado como `filter: blur(7px)` no CSS |
| #41 Excessive DB permissions | `anon` com `TRUNCATE` numa tabela que só precisava de leitura |
| #49 Poor tenant isolation | RLS filtrando linha mas não coluna — contato vazando por `select` |

Um checklist que já pegou quatro falhas reais em um único projeto se paga.

---

## GRUPO 1 — Credenciais e segredos (1-3, 11, 13-14, 29-30)

- [ ] **1. Exposed DB credentials** — credencial de banco acessível de fora
- [ ] **2. Public .env files** — `.env` servido pelo webserver ou commitado
- [ ] **3. Hardcoded secrets** — chave/token escrito no código-fonte
- [ ] **11. Logs leak secrets** — segredo aparecendo em log estruturado
- [ ] **13. Secrets in git** — segredo no histórico (não basta remover no HEAD)
- [ ] **14. Secrets in JS** — segredo no bundle do cliente (tudo que vai ao browser é público)
- [ ] **29. Exposed environments** — ambiente de staging/dev acessível publicamente
- [ ] **30. Default credentials** — `admin/admin`, senha padrão de framework

**Ferramentas:** TruffleHog, Gitleaks (histórico); `grep` no bundle de produção.

---

## GRUPO 2 — Autenticação (4, 24-26, 47, 55-56)

- [ ] **4. Weak auth** — política de senha fraca, sem lockout, sem rate limit no login
- [ ] **24. Broken password reset** — token previsível, sem expiração, reutilizável
- [ ] **25. Weak session mgmt** — sessão sem expiração, sem rotação após login
- [ ] **26. JWT secrets** — segredo fraco, algoritmo `none` aceito, sem validação de assinatura
- [ ] **47. Insecure cookie settings** — sem `HttpOnly`, `Secure`, `SameSite`
- [ ] **55. No MFA** — sem segundo fator onde o risco justifica
- [ ] **56. Account enumeration** — mensagem de erro revela se o e-mail existe

---

## GRUPO 3 — Autorização (5-6, 9, 33, 49, 51)

> **O grupo que mais falha em app gerado por IA.** A IA implementa o caminho
> feliz e esquece que o usuário pode trocar o id na URL.

- [ ] **5. Missing authz check** — endpoint autenticado mas sem checar permissão
- [ ] **6. Cross user access** — usuário A acessa recurso de B
- [ ] **9. Unprotected admin route** — `/admin` sem verificação de papel no servidor
- [ ] **33. IDOR / BOLA** — trocar o id na URL devolve dado alheio
- [ ] **49. Poor tenant isolation** — vazamento entre inquilinos/organizações
- [ ] **51. Mass assignment** — `req.body` inteiro no `update` permite escalar papel

**Teste padrão:** logado como A, iterar ids em `/api/recurso/{id}` — qualquer 200 é falha.

---

## GRUPO 4 — Banco de dados (7, 41-42, 44, 48)

- [ ] **7. Open DB permissions** — RLS ausente, ou grants além do necessário
- [ ] **41. Excessive DB permissions** — role com mais privilégio do que usa
- [ ] **42. Missing audit logs** — sem trilha de quem acessou dado sensível
- [ ] **44. No backups/restore** — backup inexistente, ou **nunca testado**
- [ ] **48. Unencrypted data** — dado sensível em claro no repouso

⚠️ **Armadilha conhecida:** RLS filtra **linha**, não **coluna**. Uma view que
contorna RLS (`security_invoker off`) precisa revogar escrita explicitamente —
foi exatamente assim que nasceu o furo do Linkerr.

---

## GRUPO 5 — Injeção e entrada (16-22, 34, 52-53)

- [ ] **16. Input validation** — entrada não validada no **servidor** (client não conta)
- [ ] **17. SQL injection** — query concatenada com entrada do usuário
- [ ] **18. NoSQL injection** — operadores (`$ne`, `$gt`) vindos do corpo da requisição
- [ ] **19. XSS** — saída não escapada, `dangerouslySetInnerHTML` com entrada
- [ ] **20. CSRF** — mutação sem token, cookie sem `SameSite`
- [ ] **21. Insecure file uploads** — sem validar magic bytes, SVG aceito, sem limite
- [ ] **22. Path traversal** — `../` no nome de arquivo chega ao filesystem
- [ ] **34. APIs + user input** — entrada repassada a API externa sem sanitizar
- [ ] **52. Command injection** — entrada em `exec`/`spawn`
- [ ] **53. Insecure deserialisation** — desserializar dado não confiável

**Payloads de teste:** `<script>alert(1)</script>` · `<img src=x onerror=alert(1)>` ·
`' OR '1'='1` · `{"$ne": null}` · `../../etc/passwd`

---

## GRUPO 6 — Exposição e vazamento (8, 10, 12, 35-36, 45, 65, 68)

- [ ] **8. Cloud service misconfig** — bucket S3/Storage público
- [ ] **10. Exposed prod debug tools** — debug toolbar, `/debug`, GraphQL playground
- [ ] **12. Verbose prod errors** — stack trace na resposta ao usuário
- [ ] **35. Exposed logs** — endpoint de log acessível
- [ ] **36. Exposed source maps** — `.map` em produção revela o código-fonte
- [ ] **45. Exposed internal dashboards** — painel interno sem auth
- [ ] **65. Sensitive info leak** — PII em resposta, header ou URL
- [ ] **68. Sensitive browser storage** — token em `localStorage` (acessível por XSS)

---

## GRUPO 7 — Configuração e rede (23, 27-28, 46, 54, 64, 69-70)

- [ ] **23. SSRF** — servidor busca URL controlada pelo usuário
- [ ] **27. Permissive CORS** — `Access-Control-Allow-Origin: *` em produção
- [ ] **28. Rate limits** — sem limite em login, cadastro, envio de e-mail, API cara
- [ ] **46. Missing security headers** — CSP, HSTS, `X-Frame-Options`, `nosniff`, `Referrer-Policy`
- [ ] **54. Misconfigured OAuth** — `redirect_uri` permissivo, sem PKCE, state ausente
- [ ] **64. Missing timeouts** — request sem timeout trava recurso
- [ ] **69. Open redirects** — `?next=` aceita URL externa
- [ ] **70. Unsecured endpoints** — websocket, GraphQL, webhook sem auth

---

## GRUPO 8 — Pagamento e lógica de negócio (32, 57-59)

> Onde o dinheiro está. A IA raramente pensa em corrida e reenvio.

- [ ] **32. FE payment checks** — validação de pagamento só no frontend
- [ ] **57. Business logic abuse** — cupom infinito, saldo negativo, desconto acumulável
- [ ] **58. Race conditions** — duas requisições simultâneas burlam limite/saldo
- [ ] **59. Webhook replay** — reenvio duplica crédito/assinatura (**exige idempotência**)
- [ ] **31. Unsigned webhooks** — webhook sem verificação de origem

---

## GRUPO 9 — Cadeia de suprimentos e CI/CD (37-38, 50, 60-63)

- [ ] **37. Vulnerable dependencies** — CVE conhecido em dependência
- [ ] **38. Malicious packages** — typosquatting, pacote comprometido
- [ ] **50. Unreviewed code** — merge sem revisão humana
- [ ] **60. Insecure CI/CD** — segredo exposto em log de build, permissão excessiva
- [ ] **61. Untrusted build actions** — action de terceiro por tag mutável
- [ ] **62. Unpinned build dependencies** — sem lockfile ou versão fixa
- [ ] **63. Checks fail open** — verificação que falha e **libera** em vez de bloquear

⚠️ **#63 é o mais traiçoeiro:** `try { verificar() } catch { /* segue */ }` —
a segurança some silenciosamente quando o serviço de verificação cai.

---

## GRUPO 10 — Segurança de IA (39-40, 66-67)

> Grupo novo, específico de app com LLM. Ignorado pela maioria dos checklists.

- [ ] **39. Prompt injection** — entrada do usuário sobrescreve instrução de sistema
- [ ] **40. Unpermissioned AI access** — o LLM recebe no contexto dado que o
      usuário não pode ver
- [ ] **66. Invalid AI output** — saída do LLM usada sem validação (SQL, comando, JSON)
- [ ] **67. Excessive AI permissions** — agente com poder de executar ação destrutiva

**Regra de ouro:** o contexto do LLM passa pela **mesma projeção de permissão**
que a resposta ao usuário. Se o usuário não pode ler, o modelo não recebe.

---

## GRUPO 11 — Monitoramento (43)

- [ ] **43. No security monitoring** — sem alerta para 401/403 em massa, pico de
      erro, tentativa de enumeração

---

## GRUPO 12 — O princípio transversal (15)

- [ ] **15. Client-only security** — **qualquer** regra de acesso aplicada apenas
      no cliente

> `disabled`, `hidden`, `blur()`, rota escondida, botão que some — **nada disso é
> controle de acesso.** Se o dado chega ao browser, o usuário o tem. A decisão
> vive no servidor, sempre.

---

## Mapa por fase do projeto

| Fase | Grupos obrigatórios |
|---|---|
| Antes do primeiro deploy | 1, 2, 3, 6 |
| Ao criar rota autenticada | 3, 5 |
| Ao aceitar entrada do usuário | 5, 6 |
| Ao integrar pagamento | 8, 9 |
| Ao adicionar LLM | 10, 12 |
| Pré-go-live (LIB-005) | **todos os 70** |
