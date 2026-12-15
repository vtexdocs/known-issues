---
title: 'Shopee Rastreamento/nota fiscal não enviados, embora a logística do pedido ainda não tenha começado.'
slug: shopee-rastreamentonota-fiscal-nao-enviados-embora-a-logistica-do-pedido-ainda-nao-tenha-comecado
status: PUBLISHED
createdAt: 2026-12-15T20:58:48.000Z
updatedAt: 2026-12-15T20:58:47.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: shopee-trackinginvoice-not-sent-while-order-logistics-has-not-started
locale: pt
kiStatus: Backlog
internalReference: 1496599
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Alguns pedidos da Shopee permanecem com a logística não iniciada no sistema da Shopee após o pagamento. Esses pedidos são integrados ao VTEX normalmente, mas o rastreamento não é atualizado na Shopee. Sempre que a integração envia a fatura, a Shopee a rejeita com a mensagem "Este pedido ainda não pode aceitar faturas".

No VTEX, o pedido é faturado normalmente, com uma fatura válida e rastreamento. No Bridge, o rastreamento do pedido mostra esse erro desde a primeira tentativa e permanece em "tentativa".

A integração ainda não lida com esse cenário da Shopee. Isso não está relacionado ao método de pagamento ou ao tipo de logística (logística da Shopee ou logística do vendedor).

## Simulação

Não há uma maneira fácil de reproduzir isso, pois o comportamento vem da Shopee. Quando acontece:

1. Um pedido da Shopee é pago e integrado ao VTEX.

2. O pedido é faturado no VTEX.

3. No Bridge, o rastreamento do pedido mostra "Este pedido ainda não pode aceitar faturas" e permanece em "tentativa".

4. Reprocessar o rastreamento no Bridge retorna o mesmo erro.

## Workaround

Abra um chamado com a Shopee para descobrir qual o fluxo correto para atualizar o pedido e resolva isso manualmente, somente pelo Shopee Seller Center. Reprocessar no Bridge não ajudará enquanto a logística do pedido não tiver sido iniciada na Shopee.