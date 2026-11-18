# LIB-007: Setup Google APIs Server-Side (Calendar, Gmail, Drive)

> Spec da biblioteca — reutilizável em qualquer projeto que precise acessar
> Calendar, Gmail ou Drive de um usuário via backend (Next.js API routes).
> **Depende de:** LIB-006 (login com Google já implementado) ou OAuth2 próprio.
> **Pré-requisito manual:** API habilitada no Cloud Console + escopos no consent screen.

---

## 1. Contexto e Motivação

Acessar dados do Google de um usuário (criar evento no Calendar, ler emails, listar arquivos do Drive) exige mais do que login. Exige que o servidor guarde um refresh token do usuário e o use para operar em nome dele. O problema clássico: `access_type: 'offline'` esquecido → nenhum refresh token → acesso para em 1 hora.

---

## 2. Business Drivers

- App precisa criar/ler/modificar dados do Google de um usuário
- Operação acontece no servidor (ex: webhook que agenda evento, cron que processa emails)
- Usuário autoriza uma vez → app opera indefinidamente sem re-autorizar

---

## 3. Resultado Esperado (Outcome)

Após a entrega: o usuário autoriza os escopos necessários uma vez. O refresh token fica guardado no Supabase. O backend consegue acessar Calendar/Gmail/Drive do usuário a qualquer momento sem interação manual, renovando o access token automaticamente.

---

## 4. Critérios de Aceite (Contrato Executável)

- [ ] DADO o fluxo de autorização QUANDO o usuário completa ENTÃO `refresh_token` é recebido e salvo no Supabase (não apenas `access_token`)
- [ ] DADO um `refresh_token` salvo QUANDO o `access_token` expira ENTÃO um novo é obtido automaticamente sem interação do usuário
- [ ] DADO o endpoint `POST /api/google/calendar/events` QUANDO chamado ENTÃO cria evento no Google Calendar do usuário autorizado
- [ ] DADO um usuário que revogou o acesso QUANDO o sistema tenta usar o token ENTÃO recebe erro claro (não silencia) e marca o token como inválido no Supabase
- [ ] DADO dados do usuário (email, calendário) QUANDO em trânsito ENTÃO não aparecem em logs (sanitizer ativo)
- [ ] DADO a tabela `google_tokens` QUANDO consultada sem autenticação ENTÃO retorna vazio (RLS ativo)

---

## 5. Fora de Escopo

- Service Account com Domain-Wide Delegation (acesso à própria conta Google da empresa, não à conta do usuário) — fluxo diferente, requer admin Google Workspace
- Upload de arquivos grandes para Drive (requer resumable upload — spec separada)
- Push notifications do Google (webhooks de Calendar/Gmail) — spec separada

---

## 6. Architecture Characteristics Requeridas

| Característica | Requisito | Por quê |
|---------------|-----------|---------|
| Segurança | Refresh tokens criptografados no Supabase | Token = acesso permanente à conta Google do usuário |
| Segurança | RLS em `google_tokens` | Usuário A não acessa token do usuário B |
| Resiliência | Renovação automática de access token | Access token expira em ~1h |
| Observabilidade | Log de erros de autenticação (sem dados sensíveis) | Detectar tokens revogados ou expirados |

---

## 7. Pré-requisito Manual (Cloud Console) — FAZER ANTES DE EXECUTAR A SPEC

```
1. No projeto GCP (o mesmo do LIB-006 ou novo):
   APIs & Services → Library → Habilitar:
   ✓ Google Calendar API         (se usar Calendar)
   ✓ Gmail API                   (se usar Gmail)
   ✓ Google Drive API            (se usar Drive)

2. OAuth consent screen → Scopes → Add or Remove Scopes:
   ✓ Calendar: https://www.googleapis.com/auth/calendar
   ✓ Gmail leitura: https://www.googleapis.com/auth/gmail.readonly
   ✓ Gmail envio: https://www.googleapis.com/auth/gmail.send
   ✓ Drive: https://www.googleapis.com/auth/drive
   ATENÇÃO: Escopos "sensíveis" e "restritos" exigem verificação do Google
   para publicação (pode demorar semanas). Durante dev, usar "Test users".

3. Se for usar o mesmo OAuth Client do LIB-006:
   Nenhuma mudança necessária no Client ID — Auth.js v5 pode incluir
   escopos adicionais no fluxo de autorização.

4. Se for um Client ID separado (recomendado para separar concerns):
   Credentials → Create → OAuth 2.0 Client ID → Web application
   + redirect URI: http://localhost:3000/api/google/callback
   + redirect URI: https://SEU_DOMINIO/api/google/callback
```

**Armadilha crítica — escopos restritos:**
Gmail e Drive têm escopos classificados como "restritos" pelo Google. Para publicar o app para todos os usuários com esses escopos, é necessário passar por revisão de segurança do Google (pode levar 4-6 semanas e custa ~$15-75k para apps com muitos usuários). Em ambientes internos ou com poucos usuários (<100), usar "Test users" no consent screen evita esse processo.

---

## 8. Design de Solução (High-Level)

**Fluxo de autorização:**
```
Usuário → clica "Conectar Google Calendar"
→ /api/google/auth (gera URL com access_type=offline + prompt=consent)
→ Google Consent Screen
→ /api/google/callback (recebe code)
→ Troca code por { access_token, refresh_token }
→ Salva tokens criptografados no Supabase (tabela google_tokens)
→ Redireciona para app
```

**Fluxo de uso (API route):**
```
/api/google/calendar/events
→ Busca refresh_token do usuário no Supabase
→ Instancia OAuth2Client com tokens
→ googleapis auto-renova access_token se expirado
→ Chama Calendar API
→ Retorna dados para o cliente
```

**Schema Supabase:**
```sql
CREATE TABLE google_tokens (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  access_token TEXT NOT NULL,        -- criptografar em repouso se possível
  refresh_token TEXT NOT NULL,       -- NUNCA logar, NUNCA expor em API
  expiry_date BIGINT,                -- timestamp Unix em ms
  scope TEXT,                        -- escopos autorizados
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id)                    -- um token por usuário
);
ALTER TABLE google_tokens ENABLE ROW LEVEL SECURITY;
-- Usuário só vê seus próprios tokens
CREATE POLICY "user_own_tokens" ON google_tokens
  FOR ALL USING (auth.uid() = user_id);
```

ADR necessário? SIM — decisão de criptografar tokens em repouso (AES vs Supabase Vault vs não criptografar)

---

## 9. Decomposição em Tarefas

| # | Tarefa | Responsável | Depende de | Critério de "done" |
|---|--------|-------------|------------|-------------------|
| 1 | Migration `google_tokens` + RLS | Gimli | PRÉ-REQUISITO MANUAL | Migration roda; RLS ativo; `SELECT` sem auth retorna vazio |
| 2 | `/api/google/auth` — gera URL de autorização com `access_type=offline` + `prompt=consent` | Gimli | #1 | URL gerada com escopos corretos |
| 3 | `/api/google/callback` — recebe code, troca por tokens, salva no Supabase | Gimli | #2 | `refresh_token` presente no Supabase após autorização |
| 4 | Helper `getGoogleClient(userId)` — busca tokens, instancia OAuth2Client, renova automaticamente | Gimli | #3 | access_token renovado automaticamente quando expirado |
| 5 | Endpoint de exemplo (ex: `GET /api/google/calendar/events`) usando o helper | Gimli | #4 | Lista eventos do Calendar do usuário autorizado |
| 6 | Tratamento de token revogado (erro `invalid_grant`) | Gimli | #4 | Sistema marca token como inválido; usuário recebe mensagem clara |
| 7 | Botão "Conectar Google [API]" na UI | Legolas | #2 | Botão inicia fluxo e mostra status da conexão (conectado/desconectado) |
| 8 | Validar todos os critérios de aceite | Galadriel | #1-#7 | 6/6 passando |
| 9 | Auditoria de segurança dos tokens | Faramir | #1-#7 | RLS verificado; tokens não expostos em logs; sem vuln crítica/alta |

---

## 10. Código de Referência

```typescript
// lib/google-client.ts — helper reutilizável
import { google } from 'googleapis'
import { createClient } from '@supabase/supabase-js'

export async function getGoogleClient(userId: string) {
  const supabase = createClient(process.env.SUPABASE_URL!, process.env.SUPABASE_SERVICE_ROLE_KEY!)
  
  const { data: tokenRow } = await supabase
    .from('google_tokens')
    .select('access_token, refresh_token, expiry_date')
    .eq('user_id', userId)
    .single()
  
  if (!tokenRow) throw new Error('Google não conectado para este usuário')
  
  const oauth2Client = new google.auth.OAuth2(
    process.env.AUTH_GOOGLE_ID,
    process.env.AUTH_GOOGLE_SECRET,
    `${process.env.NEXTAUTH_URL}/api/google/callback`
  )
  
  oauth2Client.setCredentials({
    access_token: tokenRow.access_token,
    refresh_token: tokenRow.refresh_token,
    expiry_date: tokenRow.expiry_date,
  })
  
  // Auto-renova e persiste novo access_token
  oauth2Client.on('tokens', async (tokens) => {
    await supabase.from('google_tokens')
      .update({ 
        access_token: tokens.access_token!,
        expiry_date: tokens.expiry_date,
        updated_at: new Date().toISOString()
      })
      .eq('user_id', userId)
  })
  
  return oauth2Client
}

// app/api/google/auth/route.ts — inicia fluxo OAuth
export async function GET(request: Request) {
  const oauth2Client = new google.auth.OAuth2(
    process.env.AUTH_GOOGLE_ID,
    process.env.AUTH_GOOGLE_SECRET,
    `${process.env.NEXTAUTH_URL}/api/google/callback`
  )
  
  const url = oauth2Client.generateAuthUrl({
    access_type: 'offline',   // ← OBRIGATÓRIO para refresh token
    prompt: 'consent',        // ← OBRIGATÓRIO para sempre receber refresh token
    scope: [
      'https://www.googleapis.com/auth/calendar',
      // adicionar outros escopos conforme necessidade
    ]
  })
  
  return Response.redirect(url)
}
```

---

## 11. Registro de Execução

| # | Tarefa | Agente | Status | Observação |
|---|--------|--------|--------|-----------|
| PRÉ | APIs habilitadas + escopos no consent screen | Dono do projeto (manual) | ⬜ Pendente | Ver Seção 7 |
| 1 | Migration google_tokens | Gimli | ⬜ Pendente | - |
| 2 | /api/google/auth | Gimli | ⬜ Pendente | - |
| 3 | /api/google/callback | Gimli | ⬜ Pendente | - |
| 4 | Helper getGoogleClient | Gimli | ⬜ Pendente | - |
| 5 | Endpoint de exemplo | Gimli | ⬜ Pendente | - |
| 6 | Token revogado handling | Gimli | ⬜ Pendente | - |
| 7 | Botão UI | Legolas | ⬜ Pendente | - |
| 8 | Validação | Galadriel | ⬜ Pendente | - |
| 9 | Auditoria tokens | Faramir | ⬜ Pendente | - |

**Status global:** ⬜ Pendente
