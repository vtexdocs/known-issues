---
title: 'Cancelación parcial no reembolsable tras captura automática'
slug: cancelacion-parcial-no-reembolsable-tras-captura-automatica
status: PUBLISHED
createdAt: 2026-12-04T21:29:31.000Z
updatedAt: 2026-12-08T16:30:31.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: partial-cancellation-not-refunded-after-automatic-capture
locale: es
kiStatus: Backlog
internalReference: 1492577
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

En los flujos de redirección del Protocolo de Proveedor de Pagos (PPP), el comprador regresa de la página del proveedor a través de la URL de retorno. Si este regreso se produce mientras se ejecuta la liquidación automática, el gestor de devoluciones guarda una copia obsoleta del pago sobre la que acaba de guardar la liquidación automática. La acción de liquidación automática se pierde, por lo que la pasarela no tiene constancia de que el proveedor ya haya cobrado el importe total. Una cancelación parcial posterior solo actualiza los registros de la pasarela, sin llamar al conector, por lo que no se genera ningún reembolso.

## Simulación

1. Configure un conector del PPP que apruebe pagos con `delayToAutoSettle: 1`. Cuando el conector reciba la solicitud de liquidación automática, llamará a la `returnUrl` de la solicitud de autorización y, a continuación, aprobará la liquidación.

2. Realice un pedido pagado a través de ese conector y espere unos 10 segundos. 3. En las interacciones de la transacción, aparecen los mensajes «Respuesta de liquidación recibida: [200 OK]» y «El proceso de liquidación automática procesó el pago… sin errores», pero las liquidaciones de la transacción no muestran ninguna acción de «liquidación automática».

4. Cancele parte del pedido antes de facturarlo. Las interacciones muestran «Valor cancelado: X», no se envía ninguna solicitud al conector y no se genera ningún reembolso, aunque el proveedor ya haya cobrado el importe total.

La condición de carrera depende del tiempo. Si se registra la acción de «liquidación automática», repita la prueba.

## Workaround

Si la afiliación del proveedor muestra la opción de liquidación automática, reemplace "Captura automática inmediatamente después de la autorización de pago" (o "Utilizar el comportamiento recomendado por el procesador de pagos") por una captura programada (mínimo 1 hora). Esto evita que la liquidación automática se ejecute al mismo tiempo que la devolución del cliente desde la página del proveedor. Es posible que las cancelaciones parciales realizadas antes de que se ejecute la captura programada no se reembolsen automáticamente.

Si la afiliación no muestra esta opción, no hay solución alternativa por parte del comerciante.

En todos los casos, reembolse el importe cancelado directamente al proveedor para los pedidos ya afectados.