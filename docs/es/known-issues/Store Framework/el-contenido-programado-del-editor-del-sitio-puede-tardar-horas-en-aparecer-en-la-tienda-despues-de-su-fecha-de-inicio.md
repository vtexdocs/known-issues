---
title: 'El contenido programado del editor del sitio puede tardar horas en aparecer en la tienda después de su fecha de inicio.'
slug: el-contenido-programado-del-editor-del-sitio-puede-tardar-horas-en-aparecer-en-la-tienda-despues-de-su-fecha-de-inicio
status: PUBLISHED
createdAt: 2026-12-02T17:10:56.000Z
updatedAt: 2026-12-02T17:10:56.000Z
contentType: knownIssue
productTeam: Store Framework
author: 2mXZkbi0oi061KicTExNjo
tag: Store Framework
slugEN: scheduled-site-editor-content-can-take-hours-to-appear-on-the-storefront-after-its-start-date
locale: es
kiStatus: Backlog
internalReference: 1491333
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Cuando un bloque del Editor de Sitios tiene programada una versión de contenido para comenzar en una fecha y hora determinadas, la tienda online puede seguir mostrando la versión anterior durante varias horas después de esa hora (hasta 6 o 7 horas aproximadamente). Este comportamiento es intermitente:

- Algunas solicitudes, dispositivos o navegadores muestran la nueva versión, mientras que otros siguen mostrando la antigua;

- La página se recupera automáticamente después de unas horas;

- Se recupera inmediatamente al guardar cualquier contenido en la página en el Editor de Sitios.

La programación en sí es correcta. El Editor de Sitios y el entorno myvtex muestran la nueva versión a la hora programada.

## Simulación

1. En el Editor de Sitios, abra una página en la carpeta maestra (por ejemplo, la página de inicio) y seleccione un bloque que admita versiones de contenido.

2. Cree la versión A, activa ahora, con una fecha de finalización unos 30 minutos después.

3. Cree la versión B con una fecha de inicio igual a la fecha de finalización de la versión A.
4. Antes del cambio, abre la página pública de la tienda varias veces para que se cargue con la versión A.
5. Después del cambio, abre repetidamente la página pública durante las siguientes horas en ventanas de incógnito y en diferentes dispositivos. Algunas respuestas seguirán mostrando la versión A, incluso con `x-router-cache: MISS` y una antigüedad baja, mientras que otras mostrarán la versión B.
6. En el Editor del sitio, abre la versión B y haz clic en Guardar sin realizar cambios. En pocos minutos, todas las respuestas mostrarán la versión B.

## Workaround

Después de cada cambio programado:

1. En el Editor del sitio, abre el bloque y su lista de versiones.

2. Abre la versión que acaba de comenzar (mostrada como ACTIVA) y haz clic en Guardar sin realizar cambios. Esto conserva las fechas de la versión y actualiza la página.

3. Comprueba la página pública en una ventana de incógnito y espera hasta 10 minutos.

No utilice la opción "Activar" del menú de tres puntos. Al hacerlo, se eliminan las fechas de inicio y fin de la versión, por lo que esta nunca caduca y el resto del calendario se ve afectado.