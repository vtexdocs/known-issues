---
title: 'El pedido no se actualizó tras las notificaciones de SNO: el estado de la factura, los datos de seguimiento y la factura de devolución no se propagaron.'
slug: el-pedido-no-se-actualizo-tras-las-notificaciones-de-sno-el-estado-de-la-factura-los-datos-de-seguimiento-y-la-factura-de-devolucion-no-se-propagaron
status: PUBLISHED
createdAt: 2026-03-03T22:42:44.000Z
updatedAt: 2026-12-16T22:39:42.000Z
contentType: knownIssue
productTeam: Order Management
author: 2mXZkbi0oi061KicTExNjo
tag: Order Management
slugEN: order-not-updated-after-sno-notifications-invoiced-status-tracking-data-and-return-invoice-not-propagated
locale: es
kiStatus: Backlog
internalReference: 1372902
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Hemos detectado que, en algunos casos, las notificaciones generadas en SNO no se reflejan en el pedido de Marketplace, aunque el pedido del vendedor (o de logística) sea correcto. Manifestaciones conocidas:

1. El pedido de Marketplace no alcanza el estado de "facturado", permaneciendo en "pago aprobado" u otro estado que no corresponde a una factura, a pesar de que la factura esté correctamente cumplimentada y el importe coincida con el total del pedido. El pedido del vendedor sí avanza correctamente al estado de facturado. Hemos observado que este escenario se produce debido a un conflicto al guardar la factura en SNO.

2. Los datos de seguimiento (p. ej., la URL de seguimiento) enviados tras la creación de la factura, mediante la actualización de la factura o del seguimiento, se guardan en el pedido del vendedor/logística, pero el pedido de Marketplace permanece vacío, aunque las llamadas a la API devuelvan éxito. Los eventos de estado de seguimiento (p. ej., "recogido", "entregado") pueden seguir llegando al pedido de Marketplace. 3. La factura de devolución (factura de tipo Entrada, emitida cuando un cliente devuelve artículos) se guarda en el pedido del vendedor, pero no llega al pedido del Marketplace, por lo que este no muestra la factura de devolución y se bloquea el procesamiento posterior de la devolución.

## Simulación

No existe una forma sencilla de reproducir este escenario.

## Workaround

¡Reindexaremos manualmente la factura en el SNO!