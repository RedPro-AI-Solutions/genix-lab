---
name: sociedade-libs
description: "Specs prontas: auth, observab., testes, CI, hardening, Google"
version: 1.0.0
author: Genix Lab
platforms: [linux]
---

# Biblioteca de specs prontas (LIB-001 a LIB-007)

Antes de escrever spec nova para uma dessas fundações, **instancie a LIB** para o projeto.
Elas já carregam as decisões e os erros que custaram caro em projetos anteriores.

| LIB | Para | Arquivo |
|---|---|---|
| 001 | Login email/senha com Supabase Auth (+ multi-tenant) | `references/LIB-001-setup-supabase-auth.md` |
| 002 | Observabilidade (logs, erros, uptime) | `references/LIB-002-setup-observabilidade.md` |
| 003 | Base de testes (unit + e2e) | `references/LIB-003-setup-testes-base.md` |
| 004 | CI/CD no GitHub Actions | `references/LIB-004-setup-cicd-github-actions.md` |
| 005 | Hardening de segurança antes do deploy | `references/LIB-005-hardening-seguranca-predeploy.md` |
| 006 | Login com Google | `references/LIB-006-setup-google-oauth-login.md` |
| 007 | APIs do Google no servidor | `references/LIB-007-setup-google-apis-server-side.md` |

**Ordem padrão num projeto novo:** 003 → 004 → 001 (ou 006) → 002 → 005 antes da primeira ida a produção.
