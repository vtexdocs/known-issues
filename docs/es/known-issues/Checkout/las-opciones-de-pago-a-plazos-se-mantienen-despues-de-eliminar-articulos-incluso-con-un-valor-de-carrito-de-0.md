---
title: 'Las opciones de pago a plazos se mantienen después de eliminar artículos, incluso con un valor de carrito de 0.'
slug: las-opciones-de-pago-a-plazos-se-mantienen-despues-de-eliminar-articulos-incluso-con-un-valor-de-carrito-de-0
status: PUBLISHED
createdAt: 2026-12-08T23:52:20.000Z
updatedAt: 2026-12-08T23:52:20.000Z
contentType: knownIssue
productTeam: Checkout
author: 2mXZkbi0oi061KicTExNjo
tag: Checkout
slugEN: installments-options-persistence-after-items-removal-even-with-cart-value-0
locale: es
kiStatus: Backlog
internalReference: 1493893
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Cuando se eliminan todos los artículos de un carrito, las opciones de pago a plazos (`paymentData.installmentsOptions`) se conservan en el carrito, incluso si el total actual es `0`.

## Simulación

- Crea un carrito vacío;

- Agrega cualquier cantidad de artículos;

- Mediante POST Update Cart Items, establece la cantidad de todos los artículos a `0`;

- Las opciones de pago a plazos se conservarán en el carrito.

## Workaround

N/A