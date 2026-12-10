---
title: 'Las inconsistencias en la búsqueda del catálogo pueden impedir que se muestren los productos debido a un problema de indexación.'
slug: las-inconsistencias-en-la-busqueda-del-catalogo-pueden-impedir-que-se-muestren-los-productos-debido-a-un-problema-de-indexacion
status: PUBLISHED
createdAt: 2025-11-25T20:00:17.000Z
updatedAt: 2026-12-10T22:42:40.000Z
contentType: knownIssue
productTeam: Catalog
author: 2mXZkbi0oi061KicTExNjo
tag: Catalog
slugEN: catalog-search-inconsistencies-may-not-return-products-due-to-an-indexing-issue
locale: es
kiStatus: Fixed
internalReference: 1330325
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

En ocasiones, los productos pueden no actualizarse correctamente en la Búsqueda de Catálogo durante el proceso de indexación. Como consecuencia, el producto no aparecerá en la Búsqueda de Catálogo, lo que afecta a las tiendas de Store Framework o al uso de la API. Otro efecto secundario es que la Búsqueda de Catálogo devuelva menos artículos de los solicitados (según los parámetros de paginación). También afecta a las tiendas de Portal (CMS heredado). Cabe mencionar que las tiendas de Store Framework dependen de esta API para la Página de Producto (PDP), y en estos casos, la PDP no se carga, mientras que una Página de Lista de Productos (PLP) que utilice la Búsqueda Inteligente aún puede mostrar el artículo.

## Simulación

Acceda a la PDP de un SKU afectado donde se devuelva un error 404; revise los registros de indexación en el Catálogo y compruebe la sesión GenerateAndSaveIndexDocuments. Si aparece el mensaje "omitiendo confirmación", el documento interno no se indexó correctamente.

## Workaround

Edite la información del producto para activar una indexación que actualice la información registrada en la base de datos de la Búsqueda de Catálogo. A gran escala, realice una reindexación completa de la cuenta.