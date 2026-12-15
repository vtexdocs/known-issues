---
title: 'La cancelación total después de la captura no reembolsa los intereses de los pedidos pagados a plazos con intereses.'
slug: la-cancelacion-total-despues-de-la-captura-no-reembolsa-los-intereses-de-los-pedidos-pagados-a-plazos-con-intereses
status: PUBLISHED
createdAt: 2026-12-15T18:09:17.000Z
updatedAt: 2026-12-15T18:09:17.000Z
contentType: knownIssue
productTeam: Order Management
author: 2mXZkbi0oi061KicTExNjo
tag: Order Management
slugEN: full-cancellation-after-capture-does-not-refund-the-interest-of-orders-paid-in-installments-with-interest
locale: es
kiStatus: Backlog
internalReference: 1496400
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Cuando un pedido pagado a plazos con intereses se cancela por completo después de que se haya procesado el pago, el importe reembolsado al cliente no incluye los intereses. El importe procesado es el valor del pedido más los intereses, pero la solicitud de reembolso enviada por el sistema de pedidos a la pasarela de pago se limita al valor del pedido (artículos, envío y otros totales), que no incluye los intereses. La diferencia permanece procesada y no se devuelve al cliente.

El importe del reembolso lo calcula el Sistema de Pedidos de Venta (SOS), no la pasarela de pago ni el proveedor. La pasarela solo procesa el importe que recibe en la solicitud. Cuando el pedido tiene más de un pago, la pasarela distribuye el importe recibido entre ellos según su propia regla, lo que puede resultar en un reembolso parcial de cada pago.

La solución afecta a la lógica de cálculo del reembolso y, por el momento, no hay una fecha estimada de implementación.

## Simulación

Crea un pedido pagado a plazos con intereses (por ejemplo, con dos tarjetas con planes de pago diferentes), deja que se procese el pago (factura el pedido o usa un conector con captura automática) y luego cancela el pedido completo. En los detalles de la transacción en la pasarela de pago, compara el importe total procesado con el importe total reembolsado: el reembolso será igual al valor del pedido sin intereses.

## Workaround

Para los pedidos ya afectados: solicita al departamento de Pagos que reembolse manualmente el importe restante (procesado menos reembolsado, que corresponde a los intereses) directamente en la transacción de la pasarela de pago.

No existe una solución alternativa para evitar nuevos casos.