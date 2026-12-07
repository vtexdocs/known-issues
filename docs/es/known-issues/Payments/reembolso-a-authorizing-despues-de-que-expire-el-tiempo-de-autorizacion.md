---
title: 'Reembolso a Authorizing después de que expire el tiempo de autorización.'
slug: reembolso-a-authorizing-despues-de-que-expire-el-tiempo-de-autorizacion
status: PUBLISHED
createdAt: 2026-12-07T19:16:14.000Z
updatedAt: 2026-12-07T19:21:50.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: payment-back-to-authorizing-after-authorization-timeout
locale: es
kiStatus: Backlog
internalReference: 1493318
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

En los flujos del Protocolo de Proveedor de Pagos, el conector puede enviar la devolución de llamada `approved` mientras la solicitud de autorización de la pasarela aún espera la respuesta del conector. La devolución de llamada mueve el pago al estado `Autorizado` y la transacción al estado `Aprobado`. Si la solicitud original expira (30 s), la pasarela guarda una copia obsoleta del pago sobre la actualización de la devolución de llamada. El pago vuelve al estado `Autorizando` sin `tid`/`nsu`, mientras que la transacción permanece en estado `Aprobado`, por lo que la factura nunca activa la captura.

## Simulación

No es posible realizar una simulación.

## Workaround

Actualmente no hay ninguna solución alternativa disponible.