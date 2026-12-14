---
title: 'Shopee La actualización de stock rechazada debido a la "reserva de número de stock" (campaña) puede generar pedidos sin SLA'
slug: shopee-la-actualizacion-de-stock-rechazada-debido-a-la-reserva-de-numero-de-stock-campana-puede-generar-pedidos-sin-sla
status: PUBLISHED
createdAt: 2026-12-14T18:21:03.000Z
updatedAt: 2026-12-14T18:21:03.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: shopee-stock-update-rejected-due-to-reserve-stock-number-campaign-may-generate-orders-without-sla
locale: es
kiStatus: Backlog
internalReference: 1495711
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Cuando un SKU forma parte de una campaña o acuerdo comercial en Shopee, Shopee mantiene una cantidad de stock reservada para dicho producto. Si la integración envía un valor de stock inferior a esa reserva, incluyendo 0, Shopee rechaza la actualización y el error se registra en Bridge. El producto conserva su stock anterior y aún puede venderse en Shopee. Si el SKU ya no tiene stock en VTEX, esos pedidos se crean sin un SLA disponible y generalmente se cancelan.

## Simulación

1. Tenga un SKU publicado en Shopee que forme parte de una campaña activa con stock reservado.

2. Reduzca el stock del SKU en VTEX a un valor inferior a la cantidad reservada, o a 0.
3. Verifique el registro de stock en Bridge. Aparecerá el error «El stock debe ser mayor que N (número de stock reservado) para el modelo...».

4. El producto permanece disponible en Shopee con el stock anterior. Los nuevos pedidos para ese SKU llegan a VTEX sin SLA.

## Workaround

Elimina el SKU de la campaña en el Centro de vendedores de Shopee o espera a que finalice la campaña. Luego, vuelve a enviar la actualización de stock desde Bridge.