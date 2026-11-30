---
title: 'La opción de envío vuelve a ser la más barata en los carritos divididos cuando se habilita Lean Shipping.'
slug: la-opcion-de-envio-vuelve-a-ser-la-mas-barata-en-los-carritos-divididos-cuando-se-habilita-lean-shipping
status: PUBLISHED
createdAt: 2026-11-30T14:43:55.000Z
updatedAt: 2026-11-30T14:43:55.000Z
contentType: knownIssue
productTeam: Checkout
author: 2mXZkbi0oi061KicTExNjo
tag: Checkout
slugEN: delivery-option-reverts-to-the-cheapest-one-in-split-carts-when-lean-shipping-is-enabled
locale: es
kiStatus: Backlog
internalReference: 1490046
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

En tiendas con la función de Envío optimizado activada, los clientes no pueden cambiar la opción de entrega (SLA) en un carrito dividido entre recogida y envío. Al seleccionar una opción de entrega diferente, la selección vuelve a la opción más económica, que la plataforma eligió por defecto, y esta es la opción que se guarda en el carrito.

Esto ocurre cuando cada SLA del carrito dividido corresponde a un vendedor diferente. Por ejemplo:

- Vendedor X: recogida
- Vendedor Y: envío

## Simulación

1. Utilice una tienda con la función de Envío optimizado activada (configuración de pago: "Optimizar la visualización de las opciones de entrega").

2. Cree un carrito dividido en recogida y envío; por ejemplo, un artículo de un vendedor que ofrece recogida y un segundo artículo de otro vendedor que solo se puede enviar.

3. Vaya al paso de envío e introduzca un código postal que muestre más de una opción de envío para el artículo con diferentes precios.

4. Seleccione la opción de recogida para el primer paquete de artículos. El artículo se enviará con la opción de envío más económica seleccionada automáticamente.

5. Para el artículo, seleccione una opción de envío diferente (más cara).

## Workaround

No aplica