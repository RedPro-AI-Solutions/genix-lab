# Genix Lab · squad de desenvolvimento com 11 agentes

Um squad completo de agentes para o Hermes que constrói software de ponta a ponta: do produto à produção.
Método **demo-first**: primeiro a demo completa do frontend (com dados fictícios), depois o backend que a sustenta.

## O squad

| Agente | Papel |
|---|---|
| **Einstein** | Orquestrador. Recebe o pedido, quebra em cards no kanban, acompanha. Nunca executa |
| **Sócrates** | Produto: specs, histórias de usuário, critérios de aceite, priorização |
| **Newton** | Arquitetura: ADRs, modelo de dados, auth, multi-tenant |
| **Tesla** | Backend |
| **Edison** | Frontend (tela real ligada ao banco) |
| **Da Vinci** | Design e UX, estados vazios e de erro |
| **Curie** | Qualidade: portão de testes |
| **Turing** | Segurança: portão de segurança |
| **Dumont** | DevOps: deploy e ambientes |
| **Pasteur** | SRE: incidentes |
| **Hubble** | Observabilidade: logs, métricas, alertas |

## O que tem aqui

- `perfis/<agente>/` : `SOUL.md` (a função do agente), `profile.yaml` e `config.yaml` (com o modelo em branco, para você preencher).
- `protocolo-especialista.md` : o protocolo que todo especialista segue.
- `skills/` : `einstein-orquestracao` (níveis, kanban, autonomia, status), `sociedade-checklists` (pré-produção, segurança), `sociedade-libs` (receitas LIB-001 a 007), `sociedade-arquitetura` (bibliografia).

## Como instalar

Abra o Hermes Desktop, comece uma sessão nova e peça, com esta pasta aberta:

```
Tenho a pasta genix-lab em [CAMINHO]. Crie no meu Hermes os 11 perfis de perfis/, copiando
SOUL.md e profile.yaml de cada um. Nos config.yaml, mostre os modelos e providers que EU tenho
e pergunte qual vai em cada nível (capaz: einstein, socrates, newton, turing; intermediário:
tesla, edison, davinci, curie, dumont, pasteur; barato: hubble). Só depois escreva os arquivos.
Copie também a pasta skills/ e o protocolo-especialista.md para onde o Hermes lê skills
(o SOUL cita ~/.hermes/sociedade/; ajuste o caminho se o seu for outro).
Reinicie o gateway e confirme que os 11 perfis apareceram.
```

Não deixe o agente chutar nome de modelo: nome errado faz o agente falhar em silêncio.

## Como usar

Fale só com o **Einstein**. Ele cria os cards, e o kanban acorda cada especialista. Merge e produção
são sempre seus.

Adapte à sua realidade: os agentes assumem projetos com `CLAUDE.md`, `ROADMAP.md` e `CURRENT_STATUS.md`.
