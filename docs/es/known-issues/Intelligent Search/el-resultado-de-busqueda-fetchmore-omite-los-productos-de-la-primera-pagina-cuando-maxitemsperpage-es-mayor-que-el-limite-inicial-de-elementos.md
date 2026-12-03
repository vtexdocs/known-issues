---
title: 'El resultado de búsqueda "fetchMore" omite los productos de la primera página cuando "maxItemsPerPage" es mayor que el límite inicial de elementos.'
slug: el-resultado-de-busqueda-fetchmore-omite-los-productos-de-la-primera-pagina-cuando-maxitemsperpage-es-mayor-que-el-limite-inicial-de-elementos
status: PUBLISHED
createdAt: 2026-12-03T21:20:19.000Z
updatedAt: 2026-12-03T21:20:19.000Z
contentType: knownIssue
productTeam: Intelligent Search
author: 2mXZkbi0oi061KicTExNjo
tag: Intelligent Search
slugEN: search-result-fetchmore-skips-products-on-the-first-page-when-maxitemsperpage-is-greater-than-initial-item-limit
locale: es
kiStatus: Backlog
internalReference: 1492109
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Cuando la primera página utiliza `fetchMore` para generar una PLP, `vtex.search-result` primero realiza una búsqueda limitada al límite predefinido de 18 elementos, y luego realiza una segunda búsqueda para obtener los productos restantes hasta el valor establecido en `maxItemsPerPage`.

El problema surge cuando `maxItemsPerPage` es mayor que 18 y la búsqueda devuelve más de 18 productos: la segunda búsqueda cambia a un esquema de paginación diferente. Por ejemplo, un rango de `from: 18, to: 47` se convierte en `page=2&count=30`, por lo que los productos en las posiciones 18 a 29 nunca se devuelven y no aparecen en la lista.

## Simulación

1. Abra una PLP donde `maxItemsPerPage` sea `50`.

2. Ejecute la misma búsqueda mediante la API de Búsqueda Inteligente v1.

3. Compare los resultados.

- **Comportamiento esperado:** En la página de producto, los resultados de búsqueda muestran los productos desde la posición 18 hasta la 50 para completar la primera página.

- **Comportamiento real:** La página de producto muestra los productos desde la posición 32. Los productos desde la posición 18 hasta la 49 no se muestran.

## Workaround

La solución alternativa consiste en establecer `maxItemsPerPage` en `18` o `36` en el tema de la tienda.