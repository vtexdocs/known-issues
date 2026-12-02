---
title: 'Los archivos adjuntos vinculados a múltiples SKU pueden fallar debido a tiempos de espera agotados.'
slug: los-archivos-adjuntos-vinculados-a-multiples-sku-pueden-fallar-debido-a-tiempos-de-espera-agotados
status: PUBLISHED
createdAt: 2026-12-02T22:09:23.000Z
updatedAt: 2026-12-02T22:09:23.000Z
contentType: knownIssue
productTeam: Catalog
author: 2mXZkbi0oi061KicTExNjo
tag: Catalog
slugEN: attachments-linked-to-many-skus-can-fail-due-to-timeouts
locale: es
kiStatus: Backlog
internalReference: 1491544
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Al actualizar o vincular varios SKU en un archivo adjunto, las API del catálogo pueden generar un error interno del servidor y no completar la operación. Este error se clasifica como un tiempo de espera agotado, ya que el sistema del catálogo no puede procesar completamente todos los SKU de la lista debido a la gran cantidad de SKU vinculados.

## Simulación

Cree un archivo adjunto y vincúlelo a tantos SKU como sea posible. Al alcanzar una cantidad muy alta de SKU vinculados, intente vincular otro SKU; es posible que falle con un código de respuesta 500 en la API.

## Workaround

Divida los productos en diferentes archivos adjuntos, reduciendo así la cantidad de SKU por archivo adjunto.