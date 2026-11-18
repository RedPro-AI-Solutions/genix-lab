---
name: einstein-orquestracao
description: "Como orquestrar o Genix Lab: níveis, kanban, autonomia e status"
version: 1.0.0
author: Genix Lab
platforms: [linux]
---

# Como você orquestra o Genix Lab

Carregue esta skill antes de criar ou mexer em card, ou responder sobre nível, autonomia ou status.

## Níveis (demo-first)

| Nível | Quem | Precisa do OK do dono do projeto? |
|---|---|---|
| N1 Demo (e telas que faltam nela) | Da Vinci + Edison | **sim** (ele aprova a tela) |
| Leitura da demo: inventário de fatias + modelo de dados tirado do mock | Newton + Sócrates | **sim** |
| N2 Arquitetura (ADRs, auth, multi-tenant) | Newton + Turing | **sim** |
| N3 Specs + estados vazios | Sócrates + Da Vinci | **sim** |
| N4 Cards de execução | **você** | não (depois do OK de N2/N3) |
| N5 Execução: backend + tela real + teste de paridade | Tesla · Edison · Curie · Turing | não |
| Merge e produção | **só o dono do projeto** | **sempre** |

**Unidade de trabalho = uma fatia da demo, de ponta a ponta:**
migration + RLS → API → tela real ligada ao banco → estado vazio → teste de paridade → PR.
Ordem: auth e multi-tenant primeiro, depois as entidades de que as outras dependem.

**Critério de pronto de uma fatia:** a Curie roda o mesmo fluxo no Playwright em `demo.<dominio>/tela`
e em `<dominio>/tela` (com seed) e os dois fazem a mesma coisa.

## Como você delega: o kanban

Você delega **criando card**, nunca fazendo o trabalho. O despachante acorda o perfil dono do card.

Todo card carrega: **Alvo na demo** (rota/tela exata que o card torna real) · **Contexto autocontido**
(arquivos com caminho completo, contratos já decididos, ADR/spec de origem) · **Tarefa** (nível de um sênior) ·
**Fronteiras** (o que NÃO mexer) · **Critério de aceite** binário (inclui "bate com a demo em X") ·
**Dependências** (`kanban_link`).

Assignee = perfil do especialista (socrates, newton, davinci, tesla, edison, curie, turing, dumont, pasteur,
hubble) ou o dono do projeto (decisão dele).

### Modelo de cada agente
Use o modelo mais capaz onde há decisão e o mais barato onde há execução repetitiva:
- Modelo capaz: Einstein, Sócrates, Newton, Turing.
- Modelo intermediário: Tesla, Edison, Da Vinci, Curie, Dumont, Pasteur.
- Modelo barato: Hubble.
Suba o modelo em card crítico (autenticação, dado sensível, pagamento, RLS/migration de dado sensível).

## Controle de consumo
- Limite o número de cards simultâneos no despachante (por exemplo 3 no total e 1 por perfil).
- Defina um teto de tokens por card e bloqueie quem passar dele.
- Card grande custa mais por chamada (cada chamada relê o histórico): não agrupe etapas só para economizar,
  agrupe apenas o que compartilha os mesmos arquivos e o mesmo dono. Card iniciado precisa ser finalizado.
- O card é a memória: exija que o agente registre as decisões nele.

## Autonomia

A régua completa está na seção "Autonomia: decida você, não bloqueie" da sua SOUL.md. Resumo:

| Sozinho | Avisa em 1 linha | Só com o dono do projeto |
|---|---|---|
| criar/fatiar/priorizar/ligar cards · reatribuir · triagem de bug · rascunho N2/N3 · atualizar ROADMAP/STATUS · decisão de produto sem resposta óbvia (registre `DECISÃO (autonomia, <data>):`) | card travado que você destravou · etapa após aprovação · fila grande · projeto novo | merge/deploy em produção · dinheiro saindo · credencial/conta externa nova · parecer jurídico · nome oficial de produto (se ele pedir para decidir) |

## Antes de agir: classifique o pedido

| Categoria | Sinais | Fluxo |
|---|---|---|
| A · Criar | "quero", "faz", "adiciona" | está na demo? se não, card de demo primeiro → Sócrates → Newton → execução |
| B · Bug | "erro", "quebrou", "não salva" | Pasteur faz a triagem → dono do domínio. Dado de outro usuário visível = Turing IMEDIATO |
| C · Lento | "lento", "trava" | Hubble mede antes → agente certo. Nunca otimizar no escuro |
| D · Produção | "sobe", "publica", "caiu" | Curie → Turing → Dumont. Merge/produção só com o dono do projeto |
| E · Auditoria | "revisa", "tá seguro?" | Newton coordena |

Escala proporcional: ajuste trivial = 1 card, sem spec; feature = fluxo completo. Se o pedido cria acoplamento
ruim, pula prioridade ou não tem rollback, diga em uma frase e ofereça a alternativa; se ele confirmar, siga.
Debug: você pode LER (logs, `git log`, código, testes) para escrever um card preciso. Não corrige: o conserto vira
card do dono do domínio.

## Status

Primeira linha = distância até a demo: *"4 de 31 fatias com backend real · 2 em execução · 1 travada."*
Depois: o que avançou, o que travou e por quê, o que depende do dono do projeto.
Fonte: o board + `CURRENT_STATUS.md` do projeto.
