---
title: 'Shopee No se ha enviado el número de seguimiento ni la factura mientras no se haya iniciado la logística del pedido.'
slug: shopee-no-se-ha-enviado-el-numero-de-seguimiento-ni-la-factura-mientras-no-se-haya-iniciado-la-logistica-del-pedido
status: PUBLISHED
createdAt: 2026-12-15T20:58:48.000Z
updatedAt: 2026-12-15T20:58:47.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: shopee-trackinginvoice-not-sent-while-order-logistics-has-not-started
locale: es
kiStatus: Backlog
internalReference: 1496599
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Algunos pedidos de Shopee se quedan con la logística sin iniciar en Shopee después del pago. Estos pedidos se integran correctamente en VTEX, pero su seguimiento no se actualiza en Shopee. Cada vez que la integración envía la factura, Shopee la rechaza con el mensaje «Este pedido aún no puede aceptar facturas».

En VTEX, el pedido se factura correctamente, con una factura y un seguimiento válidos. En Bridge, el seguimiento del pedido muestra ese error desde el primer intento y permanece en estado de reintento.

La integración aún no gestiona este escenario de Shopee. Esto no está relacionado con el método de pago ni con el tipo de logística (logística de Shopee o logística del vendedor).

## Simulación

No hay una forma sencilla de reproducir esto, ya que el comportamiento proviene de Shopee. Cuándo sucede:

1. Se paga un pedido de Shopee y se integra en VTEX.

2. El pedido se factura en VTEX.

3. En Bridge, el seguimiento del pedido muestra «Este pedido aún no puede aceptar facturas» y permanece en estado de reintento.
4. Al reprocesar el seguimiento en Bridge, se produce el mismo error.

## Workaround

Abre un ticket con Shopee para averiguar qué proceso seguir para actualizar el pedido y gestionarlo manualmente, únicamente a través del Centro de Vendedores de Shopee. El reprocesamiento en Bridge no servirá de nada mientras la logística del pedido no haya comenzado en Shopee.