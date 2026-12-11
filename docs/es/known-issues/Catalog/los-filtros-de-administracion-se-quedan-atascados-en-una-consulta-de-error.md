---
title: 'Los filtros de administración se quedan atascados en una consulta de error.'
slug: los-filtros-de-administracion-se-quedan-atascados-en-una-consulta-de-error
status: PUBLISHED
createdAt: 2021-02-19T21:47:34.000Z
updatedAt: 2026-12-11T14:56:33.000Z
contentType: knownIssue
productTeam: Catalog
author: 2mXZkbi0oi061KicTExNjo
tag: Catalog
slugEN: admin-filters-stuck-on-error-query
locale: es
kiStatus: Fixed
internalReference: 336435
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Actualmente, algunos usuarios, al usar los filtros persistentes del catálogo, si los datos filtrados se mueven, recibirán un mensaje de error que impedirá que la interfaz de usuario se cargue.

## Simulación

1) Filtre, usando los filtros principales del catálogo, cualquier tipo de dato, como el nombre de un producto.

2) Cambie el nombre de este producto.

3) Acceda a la misma interfaz de usuario nuevamente; aparecerá un mensaje de error.

## Workaround

Utilice otros usuarios y/o las API del catálogo para obtener los datos y/o restaurar los datos modificados a su valor anterior.