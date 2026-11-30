---
title: 'El SSR fallido devuelve un código 200 vacío almacenado en caché con TTL normal y ETag compartido.'
slug: el-ssr-fallido-devuelve-un-codigo-200-vacio-almacenado-en-cache-con-ttl-normal-y-etag-compartido
status: PUBLISHED
createdAt: 2026-11-30T22:50:58.000Z
updatedAt: 2026-11-30T22:51:48.000Z
contentType: knownIssue
productTeam: Store Framework
author: 2mXZkbi0oi061KicTExNjo
tag: Store Framework
slugEN: failed-ssr-returns-empty-200-cached-with-normal-ttl-and-shared-etag
locale: es
kiStatus: Backlog
internalReference: 1490459
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Cuando falla la renderización del lado del servidor (SSR) en vtex.render-server, la respuesta sigue siendo HTTP 200, pero el contenedor de renderización está vacío y faltan las etiquetas SEO (título, canonical, meta robots). Esta respuesta se almacena en caché como una página normal:

- **TTL de caché:** La respuesta recibe las cabeceras de caché públicas estándar (por ejemplo, s-maxage=60, stale-while-revalidate=1200) en lugar del TTL de reserva más corto. El middleware de caché se ejecuta antes de la renderización y las cabeceras se envían antes de que finalice la SSR, por lo que la bandera de reserva nunca se aplica. El enrutador y CloudFront conservan la página vacía, incluyendo el contenido obsoleto, después de que la SSR se recupera. En los casos observados, duró aproximadamente 19 minutos.

- **ETag:** La página vacía y la página completa comparten el mismo ETag, ya que el ETag proviene de las versiones de las dependencias, no del cuerpo. Una solicitud condicional puede recibir un código 304 y conservar la copia vacía.

Los motores de búsqueda pueden indexar estas páginas, lo que provoca el mensaje "Duplicado, el usuario no seleccionó la etiqueta canónica" en Search Console.

Resultado esperado: una respuesta SSR fallida no debería almacenarse en caché como una respuesta 200 normal. No debería almacenarse en caché, o debería tener un TTL mínimo y su propia ETag.

## Simulación

1. En una cuenta que utilice vtex.render-server con render-to-string, solicite repetidamente una página de producto o categoría sin cookies. Los fallos de SSR son intermitentes.

2. Cuando se produzca una respuesta de tipo "fallo", confirme que: el contenedor de renderizado está vacío, faltan las etiquetas de título y canónica, Cache-Control es público con s-maxage=60 y la ETag coincide con la página completa.

3. Compruebe x-router-cache y x-cache en solicitudes posteriores. La página vacía se sirve desde la caché, incluso como STALE_WHILE_REVALIDATE. 4. Envía una solicitud con If-None-Match configurado para esa ETag. La respuesta es 304.
5. En un entorno de prueba, fuerza la alternativa haciendo que la renderización supere el tiempo de espera de SSR.

## Workaround

temporal**
Invalidar las URL afectadas borra la estructura vacía. Esto es solo una solución provisional, ya que el problema reaparece cuando SSR vuelve a fallar. Además, añadir pliegues al código del tema de la tienda también ayudaría a SSR.