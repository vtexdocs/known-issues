---
title: 'Importe dividido negativo tras cancelación parcial en pagos con varias tarjetas'
slug: importe-dividido-negativo-tras-cancelacion-parcial-en-pagos-con-varias-tarjetas
status: PUBLISHED
createdAt: 2026-12-08T23:21:01.000Z
updatedAt: 2026-12-08T23:26:21.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: negative-split-amount-after-partial-cancellation-in-multicard-payments
locale: es
kiStatus: Backlog
internalReference: 1493881
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

En transacciones con división de pago al capturar, pagadas con más de una tarjeta, una cancelación parcial antes de la captura se deduce de la tarjeta con menor importe. Cuando la pasarela divide el importe de cada destinatario entre las tarjetas, sigue utilizando los valores originales de cada una. La última tarjeta puede recibir un importe negativo para un destinatario; el conector no lo captura y la transacción permanece en estado de «Liquidación».

## Simulación

1. Utilice un conector del Protocolo de Proveedor de Pagos con `allowsSplit: onCapture` y la división de pago habilitada.

2. Realice un pedido en un marketplace con artículos del marketplace y de un vendedor, pagados con dos tarjetas (por ejemplo, artículo del marketplace de 130,00 y artículo del vendedor de 70,00, pagados con 120,00 y 80,00).

3. Antes de la captura, cancele parcialmente el pedido (por ejemplo, 60,00 del artículo del marketplace). La cancelación se deduce de la tarjeta con menor importe. 4. Facture el pedido y verifique las solicitudes de liquidación enviadas al conector. La tarjeta de menor importe presenta un saldo negativo para un destinatario (por ejemplo, 42,00 / 78,00 en la tarjeta de 120,00 y 28,00 / -8,00 en la tarjeta restante de 20,00).

El saldo negativo depende de los valores: aparece cuando la parte correspondiente a un destinatario en la tarjeta de mayor importe supera su total tras la cancelación.

## Workaround

Actualmente no hay ninguna solución alternativa disponible.