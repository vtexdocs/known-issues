---
title: 'El PDP servido desde la caché de CDN ignora el skuId.'
slug: el-pdp-servido-desde-la-cache-de-cdn-ignora-el-skuid
status: PUBLISHED
createdAt: 2026-12-04T17:51:40.000Z
updatedAt: 2026-12-04T17:51:40.000Z
contentType: knownIssue
productTeam: Store Framework
author: 2mXZkbi0oi061KicTExNjo
tag: Store Framework
slugEN: pdp-served-from-cdn-cache-ignores-skuid
locale: es
kiStatus: Backlog
internalReference: 1492392
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

En las páginas de producto (PDP) de Store Framework, la página en caché es la misma para cualquier valor de `?skuId=`. Tras la carga, el selector de SKU conserva el resaltado de la página en caché. El contexto del producto y el botón «Añadir al carrito» utilizan el SKU de la URL del visitante. El comprador ve seleccionado un color o talla, pero se añade un SKU diferente al carrito.

Este comportamiento es intermitente. Depende de qué copia en caché de la página se esté mostrando en ese momento, y las copias se actualizan aproximadamente cada 10 minutos. La misma URL puede verse correcta en una carga e incorrecta en la siguiente. Sin `skuId`, también puede haber divergencias: la página puede mostrarse desde una copia con otro SKU resaltado, mientras que el botón utiliza el primer SKU disponible.

## Simulación

Reproducido en el tema predeterminado de la tienda, por lo que no se requiere ninguna personalización.

1. Primero, abre `https://storetheme.vtex.com/alternative-shoes/p` (sin `skuId`). Esto carga la copia en caché de la página. Observa qué color y talla aparecen resaltados en el selector de SKU (por ejemplo, Rosa / 40).

2. Luego, abre `https://storetheme.vtex.com/alternative-shoes/p?skuId=310124232` (Verde / 41). Usa un SKU diferente al predeterminado del producto. El SKU predeterminado (`310124230`) no lo reproduce.

3. Observa el selector de SKU. Conserva el resaltado de la copia en caché del paso 1 (Rosa / 40). Con JavaScript, la etiqueta puede cambiar a "Verde" mientras que el color Rosa y la talla 40 permanecen resaltados.

4. Haz clic en "Añadir al carrito". El carrito recibe Verde / 41, el SKU de la URL, no el resaltado en pantalla. 5. Si el resultado no se reproduce, inténtelo de nuevo después de unos minutos o con otro `skuId`, ya que depende de la copia en caché que se esté sirviendo.

## Workaround

No hay ninguna solución alternativa disponible.