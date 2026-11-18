# LIB-006: Setup Google OAuth — Login com Google (Auth.js v5 + Next.js + Supabase)

> Spec da biblioteca — reutilizável em qualquer projeto Next.js com login via Google.
> Instanciar: Aragorn copia para `docs/specs/`, adapta placeholders, executa.
> **Pré-requisito manual:** OAuth Client ID criado no Google Cloud Console (ver Seção 7).

---

## 1. Contexto e Motivação

Login com Google é o fluxo de autenticação mais comum em apps SaaS. O problema não é a implementação — é a sequência de passos no Google Cloud Console que sempre causa retrabalho: URI errada, variável de ambiente com nome errado, refresh token não chega. Esta spec elimina esses erros com a ordem correta e os nomes corretos.

---

## 2. Business Drivers

- Usuários preferem "Entrar com Google" a criar mais uma senha
- Menos fricção no onboarding = mais conversão
- Email verificado automaticamente — sem fluxo de confirmação

---

## 3. Resultado Esperado (Outcome)

Após a entrega: um usuário clica em "Entrar com Google", autoriza, e volta ao app autenticado. A sessão persiste. O perfil do usuário está salvo no Supabase. O fluxo funciona em localhost E em produção.

---

## 4. Critérios de Aceite (Contrato Executável)

- [ ] DADO um visitante não autenticado QUANDO clica em "Entrar com Google" ENTÃO é redirecionado para o consent screen do Google
- [ ] DADO o consent screen QUANDO o usuário autoriza ENTÃO volta ao app autenticado (sem erro `redirect_uri_mismatch`)
- [ ] DADO um usuário autenticado QUANDO a sessão expira ENTÃO consegue renovar sem re-autorizar manualmente
- [ ] DADO o comando `GET /api/auth/session` QUANDO chamado com sessão ativa ENTÃO retorna `{ user: { email, name, image } }`
- [ ] DADO um usuário novo que faz login pela primeira vez QUANDO autoriza ENTÃO um registro é criado na tabela `profiles` do Supabase
- [ ] DADO o mesmo usuário QUANDO faz login pela segunda vez ENTÃO o registro existente é atualizado (não duplicado)
- [ ] DADO o fluxo completo em localhost (`http://localhost:3000`) QUANDO testado ENTÃO funciona sem erro
- [ ] DADO o fluxo completo em produção (`https://dominio.com`) QUANDO testado ENTÃO funciona sem erro

---

## 5. Fora de Escopo

- Acesso a Gmail/Calendar/Drive do usuário (isso é LIB-007)
- Outros providers OAuth (GitHub, Microsoft) — specs separadas
- Roles e permissões (admin/user) — spec separada
- 2FA

---

## 6. Architecture Characteristics Requeridas

| Característica | Requisito | Por quê |
|---------------|-----------|---------|
| Segurança | `AUTH_SECRET` forte (32+ bytes aleatórios) | Assina e criptografa tokens de sessão |
| Segurança | Redirect URIs exatos no Cloud Console | Qualquer divergência = `redirect_uri_mismatch` |
| Observabilidade | Log de falhas de autenticação | Detectar configurações incorretas rapidamente |

---

## 7. Pré-requisito Manual (Cloud Console) — FAZER ANTES DE EXECUTAR A SPEC

> Este é o único passo que não pode ser automatizado. Fazer uma vez por projeto.

```
1. Acesse: https://console.cloud.google.com/
2. Selecione ou crie um projeto
3. Menu: APIs & Services → OAuth consent screen
   - User Type: External (para apps públicos) ou Internal (Google Workspace apenas)
   - App name, logo, domínio de suporte
   - Scopes mínimos: email, profile, openid
   - Test users (enquanto em modo "Testing")
4. Menu: APIs & Services → Credentials → Create Credentials → OAuth 2.0 Client ID
   - Application type: Web application
   - Authorized redirect URIs — adicionar TODOS:
     ✓ http://localhost:3000/api/auth/callback/google   ← EXATO, sem barra final
     ✓ https://SEU_DOMINIO.com/api/auth/callback/google ← quando tiver domínio
5. Copiar: Client ID e Client Secret
6. Salvar o client_id e o client secret no seu cofre de segredos (nunca no código)
```

**Checklist anti-retrabalho (ANTES de testar):**
- [ ] URI no Console tem `/api/auth/callback/google` no final (não só o domínio)
- [ ] URI no Console é `http://` em localhost (não `https://`)
- [ ] Client Secret está no vault, não só no `.env` local
- [ ] `AUTH_SECRET` foi gerado com `openssl rand -base64 32` (não uma string manual)

---

## 8. Design de Solução (High-Level)

- **Auth.js v5** (NextAuth) gerencia sessão e callbacks OAuth
- **Nomes de variáveis obrigatórios:** `AUTH_GOOGLE_ID` e `AUTH_GOOGLE_SECRET` — auto-detecção só funciona com esses nomes exatos
- **Supabase:** tabela `profiles` com FK para `auth.users` — sincronizada via callback `signIn`
- **Sessão:** JWT strategy (stateless) ou Database strategy (sessões no Supabase) — escolher conforme necessidade

ADR necessário? SIM se optar por Database strategy (sessões no Supabase vs JWT)

---

## 9. Decomposição em Tarefas

| # | Tarefa | Responsável | Depende de | Critério de "done" |
|---|--------|-------------|------------|-------------------|
| 1 | Instalar `next-auth@beta` e criar `auth.ts` com Google provider | Gimli | PRÉ-REQUISITO MANUAL | `npm run dev` sem erros de import |
| 2 | Criar `app/api/auth/[...nextauth]/route.ts` | Gimli | #1 | Rota responde em `GET /api/auth/providers` |
| 3 | Configurar `.env.local` com variáveis corretas | Gimli | #1 | `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET`, `AUTH_SECRET` presentes |
| 4 | Criar migration `profiles` no Supabase + RLS | Gimli | - | Migration roda; RLS ativo |
| 5 | Implementar callback `signIn` para sync com Supabase | Gimli | #1, #4 | Novo usuário cria registro; usuário existente atualiza |
| 6 | Implementar botão "Entrar com Google" na UI | Legolas | #1, #2 | Botão chama `signIn('google')` e redireciona |
| 7 | Validar fluxo completo em localhost | Galadriel | #1-#6 | 8/8 critérios de aceite passando |
| 8 | Adicionar URI de produção no Cloud Console + validar | Tom Bombadil | #7 + domínio de produção | Fluxo funciona em produção |

---

## 10. Código de Referência

```typescript
// auth.ts — setup mínimo Auth.js v5
import NextAuth from "next-auth"
import Google from "next-auth/providers/google"

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [Google],
  // AUTH_GOOGLE_ID e AUTH_GOOGLE_SECRET são auto-detectados
  callbacks: {
    async signIn({ user, account }) {
      if (account?.provider === "google") {
        // Sync com Supabase — ver tarefa #5
        await upsertProfile(user)
      }
      return true
    }
  }
})

// app/api/auth/[...nextauth]/route.ts
import { handlers } from "@/auth"
export const { GET, POST } = handlers
```

```bash
# .env.local — NOMES OBRIGATÓRIOS (auto-detecção Auth.js v5)
AUTH_GOOGLE_ID=seu_client_id_aqui
AUTH_GOOGLE_SECRET=seu_client_secret_aqui
AUTH_SECRET=gerar_com_openssl_rand_base64_32

# Gerar AUTH_SECRET:
# openssl rand -base64 32
```

---

## 11. Registro de Execução

| # | Tarefa | Agente | Status | Observação |
|---|--------|--------|--------|-----------|
| PRÉ | OAuth Client ID no Cloud Console | Dono do projeto (manual) | ⬜ Pendente | Ver Seção 7 |
| 1 | Instalar next-auth + auth.ts | Gimli | ⬜ Pendente | - |
| 2 | Route handler | Gimli | ⬜ Pendente | - |
| 3 | .env.local | Gimli | ⬜ Pendente | - |
| 4 | Migration profiles + RLS | Gimli | ⬜ Pendente | - |
| 5 | Callback signIn → Supabase | Gimli | ⬜ Pendente | - |
| 6 | Botão UI | Legolas | ⬜ Pendente | - |
| 7 | Validação localhost | Galadriel | ⬜ Pendente | - |
| 8 | URI produção + validação | Tom Bombadil | ⬜ Pendente | - |

**Status global:** ⬜ Pendente
