---
title: 'Las opciones de punto de recogida en el proceso de pago muestran incluso opciones inactivas o no válidas.'
slug: las-opciones-de-punto-de-recogida-en-el-proceso-de-pago-muestran-incluso-opciones-inactivas-o-no-validas
status: PUBLISHED
createdAt: 2021-01-27T19:32:01.000Z
updatedAt: 2026-12-10T00:10:27.000Z
contentType: knownIssue
productTeam: Logistics
author: 2mXZkbi0oi061KicTExNjo
tag: Logistics
slugEN: pickup-point-options-in-the-checkout-shows-even-inactive-or-invalid-options
locale: es
kiStatus: Fixed
internalReference: 328464
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

En la ventana emergente de puntos de recogida, las opciones que aparecen en gris son puntos de recogida cercanos a la dirección del cliente que no se calcularon como opción de envío para el carrito. Esta lista solía incluir puntos de recogida desactivados en la configuración de Logística de la tienda, para que los clientes pudieran ver las opciones que la tienda había desactivado.

Ahora, la lista de puntos de recogida solo muestra los puntos de recogida activos. Los desactivados ya no se muestran en la ventana emergente.

**Nota**: la lista de puntos de recogida en la ventana emergente no tiene en cuenta el canal de venta. Los puntos de recogida activos cercanos a la dirección del cliente pueden aparecer en gris aunque no estén disponibles para el canal de venta actual.

## Simulación

Para tener una tienda con algunos puntos de recogida desactivados o no relacionados con el canal de venta actual.

## Workaround

No se requiere ninguna acción por parte de la tienda.