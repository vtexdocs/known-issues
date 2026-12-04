---
title: 'Reembolsos de la misma operación enviados al conector con el mismo requestId'
slug: reembolsos-de-la-misma-operacion-enviados-al-conector-con-el-mismo-requestid
status: PUBLISHED
createdAt: 2026-12-04T20:11:22.000Z
updatedAt: 2026-12-04T20:11:22.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: refunds-of-the-same-operation-sent-to-the-connector-with-the-same-requestid
locale: es
kiStatus: Backlog
internalReference: 1492473
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

La pasarela reutiliza el `requestId` de la operación en cada reembolso que envía al conector. Cuando una operación genera más de un reembolso para el mismo pago, el conector recibe diferentes reembolsos con el mismo `paymentId` y `requestId`. Si el conector elimina los duplicados por `requestId`, devuelve el resultado del primer reembolso para los demás, y la pasarela los marca como completados sin que el proveedor reembolse el importe.

## Simulación

1. Utilice un conector del Protocolo de Proveedor de Pagos con `postPurchaseOperationMode: Total`, donde el conector captura el pago.

2. Realice un pedido (p. ej., 100,00) y permita que el conector lo capture.

3. Capture parte del importe a través de la API VTEX (p. ej., 30,00).

4. Cancele la transacción por completo. 5. Observe que el conector recibe dos solicitudes `POST /payments/{paymentId}/refunds` con el mismo `paymentId` y `requestId`: una por el importe capturado a través de la API y otra por el resto (p. ej., 30,00 y 70,00). Si la captura de la API es la mitad del importe del pedido, ambas solicitudes son idénticas.

## Workaround

Actualmente no hay ninguna solución alternativa disponible.

El conector puede mitigar el impacto rechazando los reembolsos cuyo total supere el importe capturado. Esto no cubre dos reembolsos con el mismo valor.