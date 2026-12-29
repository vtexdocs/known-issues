---
title: 'Shopee Stock y precio no actualizados en listados activos: "Produto em status inválido na Shopee"'
slug: shopee-stock-y-precio-no-actualizados-en-listados-activos-produto-em-status-invalido-na-shopee
status: PUBLISHED
createdAt: 2026-12-29T20:48:20.000Z
updatedAt: 2026-12-29T20:48:20.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: shopee-stock-and-price-not-updated-on-active-listings-produto-em-status-invalido-na-shopee
locale: es
kiStatus: Backlog
internalReference: 1500399
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

En algunos casos, las actualizaciones de stock y precio de un SKU se rechazan aunque su publicación esté activa en Shopee. El administrador muestra el siguiente error, mientras que el mismo SKU aparece como exitoso en la pestaña Productos: `Producto en estado inválido en Shopee. Para más detalles, verifique en el panel del marketplace.`
Como resultado, la publicación puede aparecer como agotada en Shopee incluso cuando hay stock disponible en VTEX.

## Simulación

No existe una forma sencilla de reproducir este problema. Cuando ocurre, el patrón observado es el siguiente:

- En Marketplace > Conexiones > Inventario o Precio, el SKU muestra el error anterior para el canal de Shopee.

- En Marketplace > Conexiones > Productos, el mismo SKU aparece como exitoso para el canal de Shopee.

- En el Centro de Vendedores de Shopee, la publicación está activa.

![](https://vtexhelp.zendesk.com/attachments/token/vTE1FkFNn2lDDG9EllcT5jA3F/?name=image.png)

## Workaround

Abre un ticket con el soporte de VTEX, indicando el SKU y el ID del artículo de Shopee. No elimines ni vuelvas a crear la publicación, ya que esto podría generar un duplicado.