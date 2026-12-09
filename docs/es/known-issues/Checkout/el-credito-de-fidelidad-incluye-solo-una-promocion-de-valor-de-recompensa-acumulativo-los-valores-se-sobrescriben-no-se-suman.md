---
title: 'El crédito de fidelidad incluye solo una promoción de valor de recompensa acumulativo (los valores se sobrescriben, no se suman).'
slug: el-credito-de-fidelidad-incluye-solo-una-promocion-de-valor-de-recompensa-acumulativo-los-valores-se-sobrescriben-no-se-suman
status: PUBLISHED
createdAt: 2026-12-09T17:07:59.000Z
updatedAt: 2026-12-09T17:15:08.000Z
contentType: knownIssue
productTeam: Checkout
author: 2mXZkbi0oi061KicTExNjo
tag: Checkout
slugEN: loyalty-credit-includes-only-one-cumulative-reward-value-promotion-values-overwritten-not-summed
locale: es
kiStatus: Backlog
internalReference: 1494080
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Los clientes reciben un crédito de fidelización (reembolso) menor al prometido por la tienda: cuando se aplican dos o más promociones con valor de recompensa acumulativo al mismo artículo, solo se acredita uno de sus porcentajes en lugar de la suma. Esto ocurre únicamente cuando más de una promoción coincide con el mismo artículo; una sola promoción se acredita correctamente. El sistema de pago mantiene un único valor de recompensa por artículo y lo sobrescribe con cada promoción en lugar de sumarlas, por lo que prevalece la última procesada, independientemente de cuál sea mayor.

Todas las promociones con valor de recompensa coincidente se muestran como aplicadas al carrito y al pedido.

El valor de recompensa del artículo en el carrito coincide solo con una de esas promociones.

La interacción del pedido "<valor> añadido al programa de fidelización de la tarjeta" corresponde a ese único porcentaje.

## Simulación

1. Cree dos promociones regulares con el efecto de valor de recompensa (porcentaje), por ejemplo, 10 % y 2 %, ambas marcadas como acumulativas, para el mismo SKU y política comercial.
2. Espere unos 10 minutos para que las promociones surtan efecto.

3. Añada una unidad de ese artículo a un nuevo carrito.

4. Ambas promociones aparecerán aplicadas, pero el valor de la recompensa será del 2 % del precio en lugar del 12 %.

5. Opcional: realice el pedido y facture; el crédito del Programa de Fidelización en las interacciones del pedido será del 2 % del valor del artículo.

## Workaround

No hay solución alternativa disponible.