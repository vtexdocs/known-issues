---
title: 'Cambiar el nombre de un archivo adjunto no lo actualizará.'
slug: cambiar-el-nombre-de-un-archivo-adjunto-no-lo-actualizara
status: PUBLISHED
createdAt: 2026-12-02T22:37:18.000Z
updatedAt: 2026-12-02T22:37:18.000Z
contentType: knownIssue
productTeam: Catalog
author: 2mXZkbi0oi061KicTExNjo
tag: Catalog
slugEN: changing-an-attachment-name-wont-update-it
locale: es
kiStatus: Backlog
internalReference: 1491587
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Al actualizar un archivo adjunto, si solo cambia su nombre, este no se actualizará.

## Simulación

Cree o edite un archivo adjunto y cambie únicamente su nombre. Si guarda los cambios (o ejecuta la solicitud a la API), el nombre del archivo adjunto no se actualizará.

## Workaround

Cambie otro campo además del nombre del archivo adjunto.