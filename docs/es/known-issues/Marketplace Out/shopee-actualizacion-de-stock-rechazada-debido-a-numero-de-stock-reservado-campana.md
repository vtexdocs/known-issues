---
title: 'Shopee Actualización de stock rechazada debido a "número de stock reservado" (campaña)'
slug: shopee-actualizacion-de-stock-rechazada-debido-a-numero-de-stock-reservado-campana
status: PUBLISHED
createdAt: 2026-12-15T22:11:25.000Z
updatedAt: 2026-12-15T22:11:25.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: shopee-stock-update-rejected-due-to-reserve-stock-number-campaign
locale: es
kiStatus: Backlog
internalReference: 1496761
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Cuando un SKU forma parte de una campaña o acuerdo comercial en Shopee, Shopee mantiene un stock reservado para él. Si el conector envía un valor de stock inferior a esa reserva (incluido 0), Shopee rechaza la actualización con el siguiente mensaje:
_"El stock debe ser mayor que N (número de stock reservado) para el modelo UNICA"_
La publicación conserva el stock anterior y permanece disponible para la venta en Shopee. Por este motivo, se pueden realizar pedidos de SKU que ya están agotados en VTEX, y estos llegan sin SLA disponible ("No hay SLA de entrega… Cantidad: 0").

## Simulación

1. Busca el SKU en el Bridge (Inventario).

2. Verifica el error "El stock debe ser mayor que N (número de stock reservado)".

3. Confirma en el Centro de Vendedores de Shopee que el SKU forma parte de una campaña o promoción activa.

## Workaround

Elimina el producto de la campaña/promoción directamente en el **Centro de vendedores de Shopee**. Una vez eliminada la promoción, Shopee volverá a aceptar las actualizaciones de inventario enviadas por el conector.