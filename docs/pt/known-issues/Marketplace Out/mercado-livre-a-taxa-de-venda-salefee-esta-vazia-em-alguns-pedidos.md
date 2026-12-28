---
title: 'Mercado Livre A taxa de venda (saleFee) está vazia em alguns pedidos.'
slug: mercado-livre-a-taxa-de-venda-salefee-esta-vazia-em-alguns-pedidos
status: PUBLISHED
createdAt: 2026-12-28T19:10:01.000Z
updatedAt: 2026-12-28T19:10:01.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: mercado-livre-sale-fee-salefee-is-empty-in-some-orders
locale: pt
kiStatus: Backlog
internalReference: 1499973
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Alguns pedidos do Mercado Livre são criados no VTEX com a taxa de venda (saleFee) em branco nas informações adicionais do pedido (orders_prices_and_fees).

O Mercado Livre pode fornecer a taxa somente após a criação do pedido no VTEX. Quando isso acontece, o campo permanece vazio no pedido do VTEX, mesmo depois que a taxa se torna disponível no Mercado Livre.

O pedido ainda é criado no VTEX. O impacto é sentido pelos comerciantes que usam esse campo para rastrear as comissões do Mercado Livre.

## Simulação

Este cenário não pode ser reproduzido sob demanda, pois depende de quando o Mercado Livre fornece a taxa. Para identificar um pedido afetado:

1. Abra um pedido do Mercado Livre no VTEX.

2. Nas informações adicionais, encontre orders_prices_and_fees.

3. Verifique se saleFee não tem valor. Exemplo:
orderId:0000000000000000-itemId:000-unitPrice:100.00-grossPrice:100.00-saleFee:-quantity:1

## Workaround

Verifique a taxa de venda na planilha mensal que o Mercado Livre fornece ao comerciante.

Isso não preenche o campo no pedido VTEX.