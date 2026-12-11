---
title: 'Pagos aprobados cancelados tras redirección cuando Checkout no puede leer la transacción (ConnectionRefused intermitente a Payment Gateway).'
slug: pagos-aprobados-cancelados-tras-redireccion-cuando-checkout-no-puede-leer-la-transaccion-connectionrefused-intermitente-a-payment-gateway
status: PUBLISHED
createdAt: 2026-12-11T18:00:34.000Z
updatedAt: 2026-12-11T20:57:05.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: approved-payments-cancelled-after-redirect-when-checkout-cannot-read-the-transaction-intermittent-connectionrefused-to-payment-gateway
locale: es
kiStatus: Backlog
internalReference: 1495197
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Un pago redirigido, aprobado por el proveedor de pagos, recibe, segundos después, una solicitud de cancelación de la plataforma. En las interacciones de la transacción (Administración > Transacciones):

Una aplicación externa solicitó la cancelación de esta transacción con ID = y valor RequestId = CANCELED_ORDER. Prioridad: predeterminada. Autor: vtex-service::sos-wrk::stable.

Esto ocurre cuando la plataforma no logra comunicarse con la pasarela de pago al regresar el comprador de la página de pago. El pedido se cancela a pesar de que el pago fue aprobado.

## Simulación

No es posible realizar una simulación.

## Workaround

No hay solución alternativa disponible.