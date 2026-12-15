---
title: 'Shopee Atualização de estoque rejeitada devido a "número de estoque reservado" (campanha)'
slug: shopee-atualizacao-de-estoque-rejeitada-devido-a-numero-de-estoque-reservado-campanha
status: PUBLISHED
createdAt: 2026-12-15T22:11:25.000Z
updatedAt: 2026-12-15T22:11:25.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: shopee-stock-update-rejected-due-to-reserve-stock-number-campaign
locale: pt
kiStatus: Backlog
internalReference: 1496761
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Quando um SKU faz parte de uma campanha ou acordo comercial na Shopee, a Shopee mantém um estoque reservado para ele. Se o conector enviar um valor de estoque inferior a essa reserva (incluindo 0), a Shopee rejeita a atualização com a seguinte mensagem:
_"O estoque deve ser maior que N (número de estoque reservado) para o modelo UNICA"_
O anúncio mantém o estoque anterior e permanece disponível para venda na Shopee. Por causa disso, pedidos podem ser feitos para SKUs que já estão fora de estoque na VTEX e chegam sem SLA disponível ("Não há SLA de entrega… Quantidade: 0").

## Simulação

1. Pesquise o SKU na Ponte (Estoque).

2. Verifique o erro "O estoque deve ser maior que N (número de estoque reservado)".

3. Confirme no Shopee Seller Center se o SKU está em uma campanha/promoção ativa.

## Workaround

Remova o produto da campanha/promoção diretamente no **Shopee Seller Center**. Assim que a promoção for removida, as atualizações de estoque enviadas pelo conector serão aceitas novamente pela Shopee.