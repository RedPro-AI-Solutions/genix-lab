# Checklist Anti-Retrabalho — Google OAuth

> Usar ANTES de testar qualquer fluxo Google OAuth pela primeira vez num projeto.
> 5 armadilhas confirmadas por pesquisa com 24 fontes. Cada uma já causou horas de debugging.

---

## ⚡ Checklist rápido (30 segundos antes de testar)

### Cloud Console
- [ ] **URI exata:** `http://localhost:3000/api/auth/callback/google` (não `http://localhost:3000`)
- [ ] **URI de produção adicionada** antes de fazer deploy (senão vai quebrar em prod)
- [ ] **Consent screen configurada** (App name, Support email, pelo menos email+profile nos scopes)
- [ ] **Usuário de teste adicionado** se o app ainda está em modo "Testing"

### Variáveis de ambiente (Auth.js v5)
- [ ] **`AUTH_GOOGLE_ID`** — exatamente este nome (não `GOOGLE_CLIENT_ID`, não `NEXTAUTH_GOOGLE_ID`)
- [ ] **`AUTH_GOOGLE_SECRET`** — exatamente este nome
- [ ] **`AUTH_SECRET`** gerado com `openssl rand -base64 32` (não uma string inventada)
- [ ] `.env.local` no `.gitignore` (verificar antes de qualquer commit)

### Para acesso a APIs (Calendar/Gmail/Drive)
- [ ] **`access_type: 'offline'`** no `generateAuthUrl()` — sem isso, sem refresh token
- [ ] **`prompt: 'consent'`** junto com o anterior — sem isso, refresh token só na primeira vez
- [ ] **API habilitada** no Cloud Console (Calendar API, Gmail API, Drive API)
- [ ] **Escopos adicionados** no OAuth Consent Screen (antes de testar)

---

## 🔴 As 5 armadilhas em detalhe

### Armadilha 1 — `redirect_uri_mismatch`
**Sintoma:** `Error 400: redirect_uri_mismatch` ao voltar do Google  
**Causa:** A URI no Cloud Console não bate exatamente com a URI na requisição  
**Solução:**
```
✓ Configurado no Console:  http://localhost:3000/api/auth/callback/google
✓ Enviado na requisição:   http://localhost:3000/api/auth/callback/google
                           (idênticos — sem barra, sem porta diferente)
```
**Dica:** Copie a URI do erro do browser e cole no Console. Não digitar manualmente.

---

### Armadilha 2 — Variável de ambiente com nome errado (Auth.js v5)
**Sintoma:** Login não funciona, sem erro claro, `providers` retorna Google mas sem credenciais  
**Causa:** Auth.js v5 auto-detecta só com nomes específicos  
```bash
# ❌ NÃO funciona para auto-detecção
GOOGLE_CLIENT_ID=...
NEXTAUTH_GOOGLE_CLIENT_ID=...
GOOGLE_OAUTH_CLIENT_ID=...

# ✅ Funciona
AUTH_GOOGLE_ID=...
AUTH_GOOGLE_SECRET=...
```
**Alternativa:** Passar explicitamente: `Google({ clientId: process.env.GOOGLE_CLIENT_ID, ... })`

---

### Armadilha 3 — Sem refresh token (acesso expirado em 1h)
**Sintoma:** App funciona por 1 hora, depois para de acessar Calendar/Gmail  
**Causa:** `access_type: 'offline'` não foi incluído — Google não manda refresh token  
**Solução:**
```typescript
// ✅ CORRETO — sempre incluir os dois parâmetros juntos
const url = oAuth2Client.generateAuthUrl({
  access_type: 'offline',  // ← refresh token enviado
  prompt: 'consent',       // ← garante refresh token em TODA autorização
  scope: [...]
})

// ❌ ERRADO — só access_type sem prompt=consent
const url = oAuth2Client.generateAuthUrl({
  access_type: 'offline',  // ← só na PRIMEIRA autorização envia refresh token
  scope: [...]             // ← re-autorização não envia novo token
})
```

---

### Armadilha 4 — App em modo "Testing" bloqueia usuários reais
**Sintoma:** `Error 403: access_denied` — "Este app não foi verificado"  
**Causa:** OAuth Consent Screen em modo "Testing" e o email do usuário não está na lista  
**Solução (desenvolvimento):** Adicionar o email do usuário em "Test users" no Consent Screen  
**Solução (produção):** Publicar o app (mudar de "Testing" para "In production")  
**Atenção:** Escopos "restritos" (Gmail, Drive) exigem revisão do Google para publicação em produção

---

### Armadilha 5 — Escopos insuficientes (silent failure)
**Sintoma:** Autorização funciona mas chamada de API retorna 403 ou permissão negada  
**Causa:** Escopo necessário não foi adicionado no `generateAuthUrl()` ou no Consent Screen  
**Solução:**
```typescript
// Verificar se o escopo está na lista
scope: [
  'email',                                              // básico
  'profile',                                            // básico
  'https://www.googleapis.com/auth/calendar',           // Calendar completo
  'https://www.googleapis.com/auth/calendar.readonly',  // Calendar somente leitura
  'https://www.googleapis.com/auth/gmail.send',         // Gmail envio
  'https://www.googleapis.com/auth/gmail.readonly',     // Gmail leitura
  'https://www.googleapis.com/auth/drive.readonly',     // Drive leitura
]
```
**Importante:** Se o usuário já autorizou sem o escopo e você adiciona depois, precisa de re-autorização (`prompt: 'consent'` força isso)

---

## 🗺️ Mapa mental: qual fluxo usar?

```
O que você precisa fazer?
│
├─ LOGIN DO USUÁRIO no meu app
│   └── Auth.js v5 + Google Provider (LIB-006)
│       Variáveis: AUTH_GOOGLE_ID + AUTH_GOOGLE_SECRET + AUTH_SECRET
│
├─ ACESSAR Calendar/Gmail/Drive DO USUÁRIO via backend
│   └── OAuth2 + refresh token no Supabase (LIB-007)
│       access_type: 'offline' + prompt: 'consent' OBRIGATÓRIOS
│
└─ ACESSAR MINHA PRÓPRIA CONTA Google (bot, automação interna)
    └── Service Account + Domain-Wide Delegation
        ⚠️ BLOQUEADOR: requer super-admin Google Workspace
        Se você é o admin da sua própria conta Workspace: realizável
        Se é conta @gmail.com pessoal: não disponível — use OAuth2 normal
```

---

## Scripts úteis

```bash
# Gerar AUTH_SECRET
openssl rand -base64 32

# Verificar quais APIs estão habilitadas num projeto
gcloud services list --enabled --project=MEU_PROJETO_ID

# Habilitar uma API específica
gcloud services enable calendar-json.googleapis.com --project=MEU_PROJETO_ID

# Listar Service Accounts do projeto
gcloud iam service-accounts list --project=MEU_PROJETO_ID

# Automatizar setup completo (exceto OAuth Client ID):
# o script de setup do Google do seu projeto
```
