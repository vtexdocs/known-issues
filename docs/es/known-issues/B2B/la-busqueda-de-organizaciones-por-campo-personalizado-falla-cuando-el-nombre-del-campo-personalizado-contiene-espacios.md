---
title: 'La búsqueda de organizaciones por campo personalizado falla cuando el nombre del campo personalizado contiene espacios.'
slug: la-busqueda-de-organizaciones-por-campo-personalizado-falla-cuando-el-nombre-del-campo-personalizado-contiene-espacios
status: PUBLISHED
createdAt: 2026-12-01T23:53:27.000Z
updatedAt: 2026-12-01T23:53:27.000Z
contentType: knownIssue
productTeam: B2B
author: 2mXZkbi0oi061KicTExNjo
tag: B2B
slugEN: organization-search-by-custom-field-fails-when-the-custom-field-name-has-spaces
locale: es
kiStatus: Backlog
internalReference: 1491086
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

En la administración de Organizaciones B2B (lista de Organizaciones), la búsqueda de organizaciones por un campo personalizado falla cuando el nombre de dicho campo contiene espacios (p. ej., "ID SAP"). No se devuelve ningún resultado. La consulta `getOrganizations` devuelve el error "El comando 'AND' no es válido en el filtro".

## Simulación

1. Instale `vtex.b2b-organizations-graphql` versión 2.8.0 o posterior y la versión correspondiente de `vtex.b2b-organizations`.

2. En la configuración de B2B, defina un campo personalizado de organización cuyo nombre contenga un espacio (p. ej., "ID SAP").

3. Asigne un valor a este campo personalizado en cualquier organización.

4. Vaya a **Administración > Organizaciones B2B > Organizaciones**.

5. Seleccione el campo personalizado en el filtro de campos personalizados e introduzca cualquier valor en el cuadro de búsqueda.
6. La lista no devuelve resultados y la solicitud `getOrganizations` falla con el mensaje "El comando 'AND' no es válido en el filtro".

## Workaround

Utilice nombres de campo personalizados sin espacios (por ejemplo, "IDSAP" o "id_sap") para los campos que deban poder buscarse.