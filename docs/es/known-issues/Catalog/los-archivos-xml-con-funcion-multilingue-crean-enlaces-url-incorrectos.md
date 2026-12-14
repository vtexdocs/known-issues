---
title: 'Los archivos XML con función multilingüe crean enlaces URL incorrectos.'
slug: los-archivos-xml-con-funcion-multilingue-crean-enlaces-url-incorrectos
status: PUBLISHED
createdAt: 2021-06-28T15:30:31.000Z
updatedAt: 2026-12-14T18:49:17.000Z
contentType: knownIssue
productTeam: Catalog
author: 2mXZkbi0oi061KicTExNjo
tag: Catalog
slugEN: xml-files-with-multilanguage-feature-create-wrong-url-links
locale: es
kiStatus: No Fix
internalReference: 387383
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Los archivos XML con la función multilingüe generan enlaces URL incorrectos con doble barra inclinada (`//`).

## Simulación

- Abra un archivo XML del dominio personalizado. Ejemplo: `https://storeexample.com/XMLData/file.xml`
- Abra el mismo archivo XML con el dominio `myvtex`. Ejemplo: `https://storeexample.myvtex.com/XMLData/file.xml`
- Compare el campo `link` de los productos en ambos archivos.

- **Comportamiento esperado:** El campo `link` muestra una barra inclinada (`/`) después del dominio personalizado. Ejemplo: `https://storeexample.com/product-name-478/p?idsku=479`
- **Comportamiento real:** El campo `link` muestra una barra inclinada (`//`) después del dominio personalizado. Ejemplo: `https://storeexample.com//product-name-478/p?idsku=479`

## Workaround

N/A