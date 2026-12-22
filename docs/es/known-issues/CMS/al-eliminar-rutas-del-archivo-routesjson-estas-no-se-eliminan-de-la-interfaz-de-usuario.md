---
title: 'Al eliminar rutas del archivo routes.json, estas no se eliminan de la interfaz de usuario.'
slug: al-eliminar-rutas-del-archivo-routesjson-estas-no-se-eliminan-de-la-interfaz-de-usuario
status: PUBLISHED
createdAt: 2025-01-31T23:06:29.000Z
updatedAt: 2026-12-22T17:13:38.000Z
contentType: knownIssue
productTeam: CMS
author: 2mXZkbi0oi061KicTExNjo
tag: CMS
slugEN: when-deleting-routes-from-the-routesjson-file-they-are-not-deleted-from-the-ui
locale: es
kiStatus: Backlog
internalReference: 1172460
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Cuando se elimina o se cambia el nombre de una ruta declarada en el archivo `routes.json` del tema, es posible que siga apareciendo en ****Administración > CMS > Páginas**** si la página se guardó previamente a través del administrador. La página no se puede eliminar mediante la interfaz de usuario, ya que la opción de eliminar no está disponible para las rutas declaradas por las aplicaciones.

## Simulación

1. Declara una ruta en el archivo `routes.json` de tu tema y publica el tema.

2. En el administrador, abre la página en **CMS > Páginas**, cambia su título o metaetiquetas y guarda.

3. Elimina la ruta de `routes.json` o cambia el nombre de su clave manteniendo la misma ruta, luego publica e instala la nueva versión del tema.

4. Vuelve a **CMS > Páginas**: la ruta anterior sigue apareciendo. Si se cambió el nombre de la clave, tanto la ruta anterior como la nueva aparecerán en la misma ruta.

La nueva ruta no hereda el título ni las metaetiquetas guardadas en la anterior.

## Workaround

Abre un ticket con el soporte de VTEX solicitando la eliminación de la ruta obsoleta, indicando:
- La URL de la página en el panel de administración.

Si la ruta se renombró, guarda una copia del título y las metaetiquetas de la página anterior para poder aplicarlas a la nueva después de eliminarla.