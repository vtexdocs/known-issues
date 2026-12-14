---
title: 'Pedidos bloqueados en carritos con artículos divididos y opciones de SLA divergentes.'
slug: pedidos-bloqueados-en-carritos-con-articulos-divididos-y-opciones-de-sla-divergentes
status: PUBLISHED
createdAt: 2026-12-15T00:37:26.000Z
updatedAt: 2026-12-15T00:37:25.000Z
contentType: knownIssue
productTeam: Checkout
author: 2mXZkbi0oi061KicTExNjo
tag: Checkout
slugEN: orders-blocked-in-carts-with-split-items-and-divergent-sla-options
locale: es
kiStatus: Backlog
internalReference: 1496069
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Cuando un carrito contiene artículos divididos seguidos de otro artículo que no comparte ningún SLA con el artículo dividido, se muestra el mensaje "El tipo de envío ha cambiado" en cada ejecución del proceso de pago. Los usuarios no pueden finalizar la compra con este estado del carrito.

Esta es una configuración de carrito de ejemplo:

**Artículos** **SLA**
ABC Ejemplo_1
ABC (artículo dividido) Ejemplo_1
XYZ Ejemplo_2, Ejemplo_3

Si al artículo dividido solo le siguen artículos que comparten una opción de SLA común, el problema no se manifestará.

## Simulación

- Añadir un artículo al carrito y forzar su división (por ejemplo, aplicando una promoción);

- Añadir otro artículo que no comparta un SLA común;

- Añadir los detalles de envío, asegurándose de que se mantenga la divergencia de los SLA.

## Workaround

Insertar los artículos del carrito en un orden que garantice que solo los artículos con una opción de SLA común sigan a los artículos divididos.