---
title: 'Amazon No se envía la confirmación de envío y no se muestra ningún error en Bridge cuando los artículos de la factura no coinciden con los artículos del pedido.'
slug: amazon-no-se-envia-la-confirmacion-de-envio-y-no-se-muestra-ningun-error-en-bridge-cuando-los-articulos-de-la-factura-no-coinciden-con-los-articulos-del-pedido
status: PUBLISHED
createdAt: 2026-11-07T00:20:16.000Z
updatedAt: 2026-12-29T22:43:25.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: amazon-shipping-confirmation-is-not-sent-and-no-error-is-shown-in-bridge-when-the-invoice-items-dont-match-the-order-items
locale: es
kiStatus: Backlog
internalReference: 1482337
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

En los pedidos de Amazon con envío propio, cuando la factura registrada en VTEX contiene al menos un artículo del pedido de Amazon y al menos uno que no, no se envía la confirmación de envío a Amazon. El pedido aparece como facturado en VTEX, con la factura y el número de seguimiento completos, pero permanece pendiente de envío en Amazon. No se muestra ningún registro de seguimiento ni mensaje de error en Bridge. El fallo se registra únicamente en los registros de integración, con los siguientes mensajes:

El artículo facturado en VTEX no existe en el pedido de Amazon correspondiente.

Artículo no encontrado en el pedido.

Los pedidos cuya factura incluye los mismos artículos que el pedido de Amazon se envían normalmente y su estado se muestra en Bridge.

## Simulación

1. Reciba un pedido de Amazon con envío propio.

2. Facture el pedido en VTEX, incluyendo al menos un artículo del pedido de Amazon y al menos uno que no (por ejemplo, los componentes de un kit en lugar del SKU del kit, el código de referencia en lugar del código SKU o artículos adicionales que no están en el pedido). 3. El pedido se factura en VTEX, pero Amazon no recibe la confirmación de envío.

4. En Bridge, no se muestra ningún mensaje de seguimiento para el pedido.

## Workaround

Al facturar el pedido, indique solo los artículos del pedido de Amazon, utilizando el código SKU de cada producto. Para pedidos con un kit, indique el SKU del kit en lugar de sus componentes.

Para pedidos ya facturados, confirme el envío manualmente en Amazon Seller Central.