# 20 Itens Antes de Mandar para Produção — páginas e sites

> Checklist de prontidão de **página pública**.
>
> **Nenhum destes itens é sobre "ficar bonito".** Todos são sobre ser encontrado,
> ser confiável e converter. Uma página linda sem estes 20 é uma página que não
> aparece no Google e não vende.

---

## Quem aplica

**Lúthien** (design/UX) e **Legolas** (frontend) — antes de qualquer página
pública ir ao ar. É portão, como Galadriel e Faramir: página pública não é
`[feito]` sem passar por aqui.

Não se aplica a tela interna de app autenticado (dashboard, painel) — só ao que
é público e indexável.

---

## GRUPO 1 — Conversão (2, 4, 6, 8, 9, 15, 20)

- [ ] **2. CTA acima da dobra** — a ação principal visível sem rolar
- [ ] **4. Página de Obrigado** — destino após conversão (e é onde o pixel dispara)
- [ ] **6. Cases de sucesso** — prova de que funcionou para outro
- [ ] **8. Promessa de tempo de resposta** — "respondemos em até X" reduz o atrito
      de quem hesita em enviar
- [ ] **9. CTA fixo no mobile** — a maioria do tráfego é celular; CTA que sumiu
      na rolagem é CTA que não existe
- [ ] **15. Avaliações reais** — depoimento verdadeiro, com nome e rosto
- [ ] **20. Foto real do time** — foto de banco de imagem destrói confiança mais
      do que foto nenhuma

---

## GRUPO 2 — SEO técnico (5, 10, 11, 12, 16, 17)

- [ ] **5. Mapa do site** — `sitemap.xml` enviado ao Search Console
- [ ] **10. Robots.txt** — e **conferir que não está bloqueando o site inteiro**
      (erro clássico de quem sobe de staging)
- [ ] **11. Títulos únicos por página** — `<title>` diferente em cada rota
- [ ] **12. Meta descriptions** — escritas, não geradas automaticamente
- [ ] **16. Texto alternativo nas imagens** — `alt` real; serve SEO **e**
      acessibilidade ao mesmo tempo
- [ ] **17. Schema local** — dados estruturados (`LocalBusiness`, `Organization`)

---

## GRUPO 3 — Estrutura e navegação (1, 3, 7, 14)

- [ ] **1. Página 404 personalizada** — com caminho de volta, não beco sem saída
- [ ] **3. Links internos** — páginas conectadas entre si
- [ ] **7. 5 perguntas frequentes** — responde a objeção antes que ela vire desistência
- [ ] **14. Mapa e como chegar** — para negócio com endereço físico

---

## GRUPO 4 — Compartilhamento e medição (13, 19)

- [ ] **13. Imagem de compartilhamento social** — `og:image`; sem ela, o link
      colado no WhatsApp aparece cinza e ninguém clica
- [ ] **19. Google Analytics** — ou equivalente, instalado e **verificado
      recebendo evento**

---

## GRUPO 5 — Obrigação legal (18)

- [ ] **18. Página de política de privacidade** — no Brasil, LGPD. Não é opcional
      para site que coleta qualquer dado, inclusive formulário de contato

> Cruza com o **Grupo LGPD** do Faramir: a política precisa declarar a base legal
> de cada dado coletado, não ser texto genérico copiado.

---

## Ordem de execução sugerida

1. **Bloqueia o lançamento:** 10 (robots), 18 (privacidade), 19 (analytics)
   — errar aqui custa tráfego zero, multa ou cegueira total.
2. **Primeira semana:** 1, 2, 5, 9, 11, 12, 13
3. **Conforme o conteúdo existir:** 3, 4, 6, 7, 8, 14, 15, 16, 17, 20

O item 20 (foto real do time) e o 15 (avaliações reais) dependem de material que
o cliente precisa fornecer — pedir cedo, porque costuma ser o que mais atrasa.
