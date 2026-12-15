---
title: 'El pedido se queda atascado en "Pago pendiente" tras la aprobación antifraude (el flujo de pago se detiene en "Riesgo aprobado").'
slug: el-pedido-se-queda-atascado-en-pago-pendiente-tras-la-aprobacion-antifraude-el-flujo-de-pago-se-detiene-en-riesgo-aprobado
status: PUBLISHED
createdAt: 2026-12-15T15:43:32.000Z
updatedAt: 2026-12-15T15:43:32.000Z
contentType: knownIssue
productTeam: Payments
author: 2mXZkbi0oi061KicTExNjo
tag: Payments
slugEN: order-stuck-in-payment-pending-after-antifraud-approval-payment-flow-halts-at-risk-approved
locale: es
kiStatus: Backlog
internalReference: 1496241
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

El pedido permanece en estado "Pago pendiente" indefinidamente, a pesar de que el proveedor de pagos lo autorizó y el sistema antifraude lo aprobó. Esto ocurre cuando falla una vez el paso que lleva la transacción de la aprobación antifraude a la aprobación final. Los reintentos automáticos no se reanudan desde ese punto y se detienen tras varios intentos.

El estado de la transacción en el panel de administración permanece en "Riesgo aprobado" y nunca cambia a "Aprobado".
El estado del pago es "Autorizado" y la interacción antifraude muestra la aprobación.
Las interacciones de la transacción muestran fallos repetidos: "No se puede avanzar de Riesgo aprobado a Autorizado".

## Simulación

No se puede reproducir a demanda: el problema depende de un fallo intermitente de concurrencia en el procesamiento interno. Para confirmar un caso:

1. El estado de la transacción es Riesgo aprobado, sin cambios de estado posteriores.

2. El pago está autorizado, con una respuesta de aprobación del proveedor de pagos.

3. La interacción antifraude muestra la aprobación.

Nota: La transacción nunca llegó a la fase de aprobación. Si la hubiera alcanzado, consulte la nota técnica KI 1456295.

## Workaround

Abra una incidencia con el equipo técnico de Pagos (Soporte de Producto - Pagos) para reanudar la aprobación de la transacción.