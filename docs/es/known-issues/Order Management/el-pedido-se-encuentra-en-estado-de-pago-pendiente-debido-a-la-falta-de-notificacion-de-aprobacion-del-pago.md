---
title: 'El pedido se encuentra en estado de pago pendiente debido a la falta de notificación de aprobación del pago.'
slug: el-pedido-se-encuentra-en-estado-de-pago-pendiente-debido-a-la-falta-de-notificacion-de-aprobacion-del-pago
status: PUBLISHED
createdAt: 2024-05-10T16:44:04.000Z
updatedAt: 2026-12-16T23:36:01.000Z
contentType: knownIssue
productTeam: Order Management
author: 2mXZkbi0oi061KicTExNjo
tag: Order Management
slugEN: order-stuck-in-payment-pending-status-due-to-missing-payment-approved-notification
locale: es
kiStatus: Fixed
internalReference: 1031035
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Cuando un pedido se encuentra en estado "Pago pendiente", se espera que se registre una notificación de pago en el módulo de Pedidos. Durante esta etapa, pueden surgir problemas en el procesamiento de eventos.

El OMS recibe una notificación a través de un punto final de devolución de llamada que se activa cuando la pasarela recibe un mensaje de postback. Este mensaje se genera cada vez que una transacción alcanza estados específicos (como _Aprobado_) y luego es procesado por un proceso que indica a la pasarela que llame al punto final de devolución de llamada, actualizando así el OMS sobre el nuevo estado de la transacción.

En estos casos, el postback se envía correctamente, el OMS lo recibe y responde con éxito, pero el pedido permanece bloqueado debido a un error no registrado en el OMS.

En otras palabras, la pasarela cumple su función correctamente, mientras que algún error en el procesamiento del OMS impide que el pedido avance.

## Simulación

No es posible simular este comportamiento.

## Workaround

Póngase en contacto con nuestro equipo de soporte para que puedan utilizar la herramienta interna de resolución de problemas.