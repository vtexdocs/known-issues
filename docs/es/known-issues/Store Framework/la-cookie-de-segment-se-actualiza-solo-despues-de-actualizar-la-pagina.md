---
title: 'La cookie de Segment se actualiza solo después de actualizar la página.'
slug: la-cookie-de-segment-se-actualiza-solo-despues-de-actualizar-la-pagina
status: PUBLISHED
createdAt: 2022-08-29T16:22:23.000Z
updatedAt: 2026-12-16T23:11:42.000Z
contentType: knownIssue
productTeam: Store Framework
author: 2mXZkbi0oi061KicTExNjo
tag: Store Framework
slugEN: segment-cookie-updated-only-after-refreshing-the-page
locale: es
kiStatus: Backlog
internalReference: 647116
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Algunas funciones y componentes de VTEX pueden usar los datos solicitados a la cookie de segmento para mostrar información (como precio, datos de promociones, disponibilidad de SKU, etc.) en la tienda online. Esta cookie se almacena en el navegador del usuario al crearse la sesión. En ocasiones, sobre todo en escenarios dinámicos donde se requieren cambios en la interfaz que activan una actualización de la cookie de segmento, la cookie pierde algunos datos. Esto se debe a un comportamiento en tiempo de ejecución de renderizado que no activa un cambio de segmento en el contexto.

Cómo recuperar la información de la sesión:
https://developers.vtex.com/vtex-rest-api/reference/getsession

Puede obtener los datos de la cookie de segmento mediante el token de segmento:

- Abra la consola del navegador;

- Decodifique el token de segmento que se presenta en el objeto de tiempo de ejecución de renderizado;
- En la consola, ejecuta: `atob(__RUNTIME__.segmentToken)`

![](https://vtexhelp.zendesk.com/attachments/token/wHuslnrutSh5W2CZS4FlHBm0d/?name=Captura+de+Tela+2022-09-23+a%CC%80s+14.09.57.png)

## Simulación

- Selecciona una tienda que muestre información basada en datos de una cookie de Segment:
- Ej.: Se muestran diferentes precios según la identificación del cliente (relacionado con tablas de precios);

- Obtén los datos de la cookie de Segment en diferentes escenarios usando la aplicación que recupera la identificación del usuario;

## Workaround

Actualiza la página