---
title: 'Las promociones "Más por menos" restringidas por colección se aplican a los SKU cuyo ID coincide con el ID de la colección.'
slug: las-promociones-mas-por-menos-restringidas-por-coleccion-se-aplican-a-los-sku-cuyo-id-coincide-con-el-id-de-la-coleccion
status: PUBLISHED
createdAt: 2026-12-30T14:40:10.000Z
updatedAt: 2026-12-30T14:46:28.000Z
contentType: knownIssue
productTeam: Pricing & Promotions
author: 2mXZkbi0oi061KicTExNjo
tag: Pricing & Promotions
slugEN: more-for-less-promotions-restricted-by-collection-apply-to-skus-whose-id-matches-the-collection-id
locale: es
kiStatus: Backlog
internalReference: 1500588
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Las promociones «Más por Menos» que utilizan una colección como condición también pueden aplicarse a SKU que no pertenecen a dicha colección. Esto ocurre cuando un SKU no pertenece a ninguna colección y su ID coincide con el ID de una colección configurada en la promoción. En este caso, la promoción considera el SKU como parte de la colección y aplica el descuento.

Los SKU que pertenecen al menos a una colección no se ven afectados. Este problema no se presenta en otros tipos de promociones con condiciones de colección, como el Descuento Progresivo.

## Simulación

1. Crea una promoción «Más por Menos» cuya única condición sea una colección, por ejemplo, la colección 2867.
2. Asegúrate de que exista un SKU cuyo ID coincida con el ID de la colección (SKU 2867) y que este SKU no pertenezca a la colección 2867 ni a ninguna otra.

3. Agrega la cantidad mínima del SKU 2867 al carrito.
4. La promoción se aplica al SKU 2867, aunque no forma parte de la colección.

## Workaround

- En la promoción, utilice una lista de SKU en lugar de una colección.

- O asegúrese de que cada SKU vendido en la tienda pertenezca al menos a una colección, para que la promoción verifique las colecciones reales del SKU en lugar de su ID.