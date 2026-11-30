---
title: 'Facebook Los productos agotados aparecen incompletos en el catálogo de Facebook.'
slug: facebook-los-productos-agotados-aparecen-incompletos-en-el-catalogo-de-facebook
status: PUBLISHED
createdAt: 2026-11-30T19:54:26.000Z
updatedAt: 2026-11-30T19:54:26.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: facebook-outofstock-products-appear-incomplete-in-the-facebook-catalog
locale: es
kiStatus: Backlog
internalReference: 1490278
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

En la integración con Facebook, los productos activos que no tienen stock pueden aparecer en el catálogo de Meta sin nombre, precio ni marca, y en algunos casos sin enlace ni imagen. Estos artículos se muestran como "agotados". Al eliminarlos manualmente del catálogo de Meta, vuelven a aparecer incompletos tras una nueva actualización de producto o una carga de producto en Facebook.

## Simulación

1. Tenga un producto activo y agotado en la política comercial utilizada por la integración con Facebook que no exista con datos completos en el catálogo de Meta.

2. Actualice el producto o cargue el producto en Facebook.

3. En el catálogo de Meta, el artículo aparece solo con su ID y la disponibilidad "agotado", sin nombre, precio ni marca.

4. Elimine el artículo del catálogo de Meta y actualice el producto de nuevo: el artículo vuelve a aparecer incompleto.

## Workaround

• En lugar de eliminar los artículos incompletos, archívelos en el catálogo de Meta. Según la documentación de Meta, solo se muestran los artículos activos en anuncios y tiendas, y Meta recomienda archivarlos en lugar de eliminarlos (Campos del catálogo, Inventario). Recomendamos probar con un solo artículo antes de aplicarlo a todos, confirmando que permanece archivado tras una nueva actualización de producto.

• No elimine estos artículos del catálogo de Meta ni solicite la carga del producto a Facebook, ya que se volverán a crear incompletos.

• Para los productos que ya no se venderán, desactive el SKU en VTEX. Se eliminará del catálogo de Meta en la próxima actualización.