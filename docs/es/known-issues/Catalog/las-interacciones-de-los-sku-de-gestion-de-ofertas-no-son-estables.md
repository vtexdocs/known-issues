---
title: 'Las interacciones de los SKU de Gestión de Ofertas no son estables.'
slug: las-interacciones-de-los-sku-de-gestion-de-ofertas-no-son-estables
status: PUBLISHED
createdAt: 2023-02-02T19:28:58.000Z
updatedAt: 2026-12-08T22:30:48.000Z
contentType: knownIssue
productTeam: Catalog
author: 2mXZkbi0oi061KicTExNjo
tag: Catalog
slugEN: offers-management-skus-interactions-are-not-stable
locale: es
kiStatus: Fixed
internalReference: 745738
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Actualmente, el sistema de gestión de ofertas muestra el estado de los SKU enviados por un vendedor a un marketplace, así como sus interacciones y registros de acciones como actualizaciones de precio y stock.

Estos registros no son estables en este sistema; a veces se envían correctamente y otras veces no.

Un ejemplo más claro es:

Si se produce un error al intentar enviar el SKU, su estado cambia a "error" en la interfaz de usuario.

Posteriormente, el vendedor puede ajustar el SKU según sea necesario y volver a indexarlo para enviarlo de nuevo.

En este caso, incluso si el SKU se envía correctamente al marketplace y está disponible para su aprobación, en el sistema de gestión de ofertas permanece (a veces) con el estado de error.

Este estado es incorrecto, ya que el SKU ya se envió.

Sin embargo, esto no ocurre siempre. Esto significa que el estado no es fiable.

## Simulación

1. Crea un SKU en la plataforma del vendedor con algún error (por ejemplo, sin imagen).

2. Envía el SKU al marketplace. Observa que aparecerá con un estado de error en la interfaz de Gestión de Ofertas.

3. Corrige el error (en este caso, añade imágenes) y vuelve a indexar el SKU.

4. Puede ocurrir que el estado de error no desaparezca de la interfaz, aunque el SKU se haya enviado correctamente al marketplace.

## Workaround

No es necesario aplicar ninguna solución alternativa, ya que el SKU se envió correctamente (o las actualizaciones se realizaron correctamente).