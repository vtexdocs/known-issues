---
title: 'Actualización del estado de las solicitudes de fallos de las organizaciones'
slug: actualizacion-del-estado-de-las-solicitudes-de-fallos-de-las-organizaciones
status: PUBLISHED
createdAt: 2025-08-12T23:11:11.000Z
updatedAt: 2026-12-21T21:49:59.000Z
contentType: knownIssue
productTeam: B2B
author: 2mXZkbi0oi061KicTExNjo
tag: B2B
slugEN: failure-in-organizations-requests-status-update
locale: es
kiStatus: Backlog
internalReference: 1275305
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Al aprobar una solicitud de organización en la Suite B2B, es posible que el estado de la solicitud no se actualice correctamente después de crear la organización, quedando en estado «Pendiente».

Esto ocurre por una razón desconocida y se conocen dos posibles escenarios:

- La organización se crea correctamente, pero el estado de la solicitud no se actualiza;

- La organización se crea de forma incompleta, faltando información del centro de costos y los usuarios, y el estado no se actualiza.

## Simulación

No es posible reproducir el problema.

## Workaround

Cuando la organización se crea correctamente (con usuarios y centro de costos), puede solicitar una sincronización de estado al equipo de soporte de VTEX.

Cuando la organización se crea sin usuarios ni centro de costos, debe eliminarse mediante una solicitud `deleteOrganization` a través de GraphQL. La solicitud de organización puede aprobarse nuevamente después de eliminar la organización defectuosa creada previamente.