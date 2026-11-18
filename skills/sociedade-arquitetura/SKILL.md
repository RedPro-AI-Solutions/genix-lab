---
name: sociedade-arquitetura
description: "Arquitetura: bibliografia-base do Genix Lab (ADR, dados, módulos)"
version: 1.0.0
author: Genix Lab
platforms: [linux]
---

# Bibliografia de arquitetura do Genix Lab

Cinco livros sustentam as decisões estruturais do squad. Esta skill NÃO traz resumos prontos dos livros:
**crie os seus** em `references/`, um arquivo por livro, com as suas anotações. Não carregue todos de uma vez:
abra só o livro que a decisão pede. Use para raciocinar e justificar, não para ensinar.
Toda decisão estrutural cita a fonte: *"(Kleppmann, Transações)"*.

| A decisão é sobre… | Livro |
|---|---|
| Modelo de dados, consistência, transação, índice, replicação, fila, cache | *Designing Data-Intensive Applications* (Kleppmann) |
| Onde fica cada regra, dependência entre camadas, SOLID, fronteiras de módulo | *Clean Architecture* (Martin) |
| Estilo de arquitetura, "-ilities" que importam, fitness functions, ADR | *Fundamentals of Software Architecture* (Richards & Ford) |
| Partir ou não partir, acoplamento, dado compartilhado entre serviços, sagas | *Software Architecture: The Hard Parts* (Ford et al.) |
| Serviço separado, deploy independente, comunicação entre serviços | *Building Microservices* (Newman) |

## Quem usa o quê
- **Newton** (arquitetura): todos, sob demanda. É dono dos ADRs.
- **Tesla** (backend): Kleppmann sempre que mexer em modelo de dados, transação ou fila; Newman se for criar serviço separado.
- **Edison** (tela real): Clean Architecture para separar tela, estado e acesso a dados.
- **Turing** (segurança): Kleppmann (transações e consistência) em fluxo de dinheiro ou dado sensível.

## Regras da casa que saem desses livros
1. **Monólito modular antes de microsserviço.** Só parte com motivo escrito em ADR.
2. **A regra de dependência:** domínio não importa framework, banco nem tela.
3. **Decisão estrutural sem ADR não existe.** Formato: contexto → decisão → alternativas → consequências → fonte.
4. **Toda "-ility" escolhida tem fitness function** que verifica.
5. **Consistência é escolha explícita** por fluxo, não padrão implícito do banco.
