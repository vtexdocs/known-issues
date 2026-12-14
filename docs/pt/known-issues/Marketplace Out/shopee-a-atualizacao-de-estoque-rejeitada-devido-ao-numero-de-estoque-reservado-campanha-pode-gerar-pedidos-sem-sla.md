---
title: 'Shopee A atualização de estoque rejeitada devido ao "número de estoque reservado" (campanha) pode gerar pedidos sem SLA.'
slug: shopee-a-atualizacao-de-estoque-rejeitada-devido-ao-numero-de-estoque-reservado-campanha-pode-gerar-pedidos-sem-sla
status: PUBLISHED
createdAt: 2026-12-14T18:21:03.000Z
updatedAt: 2026-12-14T18:21:03.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: shopee-stock-update-rejected-due-to-reserve-stock-number-campaign-may-generate-orders-without-sla
locale: pt
kiStatus: Backlog
internalReference: 1495711
---

>ℹ️ Este problema conhecido foi traduzido automaticamente do inglês.

## Sumário

Quando um SKU faz parte de uma campanha ou acordo comercial na Shopee, a Shopee mantém uma quantidade de estoque reservada para ele. Se a integração enviar um valor de estoque inferior a essa reserva, incluindo 0, a Shopee rejeita a atualização e o erro é registrado na Bridge. O anúncio mantém seu estoque anterior e ainda pode ser vendido na Shopee. Se o SKU não tiver mais estoque na VTEX, esses pedidos serão criados sem um SLA disponível e geralmente serão cancelados.

## Simulação

1. Tenha um SKU listado na Shopee que esteja em uma campanha ativa com estoque reservado.

2. Reduza o estoque do SKU na VTEX para um valor abaixo da quantidade reservada ou para 0.
3. Verifique o registro de estoque na Bridge. Ele mostra o erro `O estoque deve ser maior que N (número de estoque reservado) para o modelo ...`.

4. O anúncio permanece disponível na Shopee com o estoque anterior. Novos pedidos para esse SKU chegam à VTEX sem SLA.

## Workaround

Remova o SKU da campanha no Shopee Seller Center ou aguarde o término da campanha. Em seguida, reenvie a atualização de estoque a partir da plataforma Bridge.