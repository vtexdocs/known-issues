---
title: 'Mercado Livre La tarifa de venta (saleFee) está vacía en algunos pedidos.'
slug: mercado-livre-la-tarifa-de-venta-salefee-esta-vacia-en-algunos-pedidos
status: PUBLISHED
createdAt: 2026-12-28T19:10:01.000Z
updatedAt: 2026-12-28T19:10:01.000Z
contentType: knownIssue
productTeam: Marketplace Out
author: 2mXZkbi0oi061KicTExNjo
tag: Marketplace Out
slugEN: mercado-livre-sale-fee-salefee-is-empty-in-some-orders
locale: es
kiStatus: Backlog
internalReference: 1499973
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Algunos pedidos de Mercado Livre se crean en VTEX con la comisión de venta (saleFee) vacía en la información adicional del pedido (orders_prices_and_fees).

Mercado Livre puede proporcionar la comisión solo después de que el pedido se haya creado en VTEX. En este caso, el campo permanece vacío en el pedido de VTEX, incluso después de que la comisión esté disponible en Mercado Livre.

El pedido se crea igualmente en VTEX. El impacto se produce en los comercios que utilizan este campo para el seguimiento de las comisiones de Mercado Livre.

## Simulación

Este escenario no se puede reproducir a demanda, ya que depende del momento en que Mercado Livre proporciona la comisión. Para identificar un pedido afectado:

1. Abra un pedido de Mercado Livre en VTEX.

2. En la información adicional, busque orders_prices_and_fees.

3. Compruebe que saleFee no tenga ningún valor. Ejemplo:
orderId:0000000000000000-itemId:000-unitPrice:100.00-grossPrice:100.00-saleFee:-quantity:1

## Workaround

Verifique la comisión de venta en la hoja de cálculo mensual que Mercado Livre proporciona al comerciante.

Esto no completa el campo en el pedido VTEX.