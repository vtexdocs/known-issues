---
title: 'No se reembolsa la cancelación parcial cuando la devolución del comprador sobrescribe el pago automático.'
slug: no-se-reembolsa-la-cancelacion-parcial-cuando-la-devolucion-del-comprador-sobrescribe-el-pago-automatico
status: PUBLISHED
createdAt: 2026-12-04T21:29:31.000Z
updatedAt: 2026-12-04T21:29:31.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: partial-cancellation-not-refunded-when-the-shoppers-return-overwrites-the-autosettlement
locale: es
kiStatus: Backlog
internalReference: 1492577
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

En los flujos de redirección del Protocolo de Proveedor de Pagos (PPP), el comprador regresa de la página del proveedor a través de la URL de retorno. Si este retorno se produce mientras se ejecuta la liquidación automática, el gestor de devoluciones guarda una copia obsoleta del pago sobre la que la liquidación automática acaba de guardar. La acción de liquidación automática se pierde y el pago vuelve al estado «Autorizado», aunque el proveedor ya haya cobrado el importe total. Una cancelación parcial posterior solo actualiza los registros de la pasarela de pago, sin llamar al conector, por lo que no se genera ningún reembolso.

## Simulación

No es posible realizar una simulación.

## Workaround

Actualmente no hay ninguna solución alternativa disponible. El comerciante puede reembolsar el importe cancelado directamente al proveedor.