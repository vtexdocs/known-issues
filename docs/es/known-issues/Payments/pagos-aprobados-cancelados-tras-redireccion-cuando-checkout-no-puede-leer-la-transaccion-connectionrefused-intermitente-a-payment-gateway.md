---
title: 'Pagos aprobados cancelados tras redirección cuando Checkout no puede leer la transacción (ConnectionRefused intermitente a Payment Gateway).'
slug: pagos-aprobados-cancelados-tras-redireccion-cuando-checkout-no-puede-leer-la-transaccion-connectionrefused-intermitente-a-payment-gateway
status: PUBLISHED
createdAt: 2026-12-11T18:00:34.000Z
updatedAt: 2026-12-11T18:00:34.000Z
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

Tras la aprobación de un pago por redirección por parte del conector, la función gatewayCallback de Checkout lee la transacción de la pasarela de pago (`GET /api/payments/pvt/transactions/{id}`). En ocasiones, esta solicitud se rechaza antes de llegar a la pasarela (Janus registra `ProxyError / ConnectionRefused` para la aplicación `payment`). Checkout no dispone de un mecanismo de reintento para esta lectura (`GetConnectorTransactionAsync`), por lo que trata el pedido como un error de creación y lo envía a cancelación. La orquestación de pedidos (`sos-wrk`) cancela entonces la transacción ya aprobada.

Resultado esperado: el pedido se crea con el pago aprobado. Resultado real: el pedido y el pago se cancelan segundos después de la aprobación.

## Simulación

No es posible realizar una simulación.

## Workaround

No hay solución alternativa disponible.