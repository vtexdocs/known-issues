---
title: 'El contenido programado del editor del sitio puede tardar horas en aparecer en la tienda después de su fecha de inicio.'
slug: el-contenido-programado-del-editor-del-sitio-puede-tardar-horas-en-aparecer-en-la-tienda-despues-de-su-fecha-de-inicio
status: PUBLISHED
createdAt: 2026-12-02T17:10:56.000Z
updatedAt: 2026-12-02T20:30:02.000Z
contentType: knownIssue
productTeam: Store Framework
author: 2mXZkbi0oi061KicTExNjo
tag: Store Framework
slugEN: scheduled-site-editor-content-can-take-hours-to-appear-on-the-storefront-after-its-start-date
locale: es
kiStatus: Backlog
internalReference: 1491333
---

>ℹ️ Este problema conocido ha sido traducido automáticamente del inglés.

## Sumario

Cuando un bloque del Editor del sitio tiene programada una versión de contenido para comenzar en una fecha y hora determinadas, la tienda puede seguir mostrando la versión anterior durante varias horas después de esa hora (hasta 6 o 7 horas aproximadamente).

Este comportamiento es intermitente: algunas solicitudes, dispositivos o navegadores muestran la nueva versión, mientras que otros siguen mostrando la antigua. La página permanece desactualizada hasta que se guarda el contenido en el Editor del sitio. En los casos que pudimos verificar, la página se corrigió después de guardarla, no por sí sola. La programación en sí es correcta. El Editor del sitio y el entorno myvtex muestran la nueva versión a la hora programada. El retraso se produce en el dominio propio de la tienda.

## Simulación

No pudimos reproducir este problema en una tienda de prueba: en myvtex y en los espacios de trabajo, el cambio se produce a tiempo. Los pasos que se describen a continuación detallan lo observado en las tiendas afectadas con su propio dominio y tráfico habitual.

1. En el Editor del sitio, abra una página en la carpeta maestra (por ejemplo, la página de inicio) y seleccione un bloque que admita versiones de contenido. 2. Crea la versión A, activa ahora, con una fecha de finalización unos 30 minutos después.

3. Crea la versión B con una fecha de inicio igual a la fecha de finalización de la versión A.

4. Antes del cambio, abre la página pública de la tienda varias veces para que se cargue con la versión A.
5. Después del cambio, abre repetidamente la página pública durante las siguientes horas en ventanas de incógnito y en diferentes dispositivos. Algunas respuestas seguirán mostrando la versión A, incluso con `x-router-cache: MISS` y una antigüedad baja, mientras que otras mostrarán la versión B.
6. En el Editor del sitio, abre la versión B, cambia su nombre y haz clic en Guardar. Resultado esperado: la página pública cambia a la versión B. El tiempo que tarda aún no se ha medido.

## Workaround

Después de cada cambio programado:

1. En el Editor del sitio, recargue la página, abra el bloque y su lista de versiones.

2. Haga clic en la tarjeta de la versión que acaba de iniciarse (mostrada como ACTIVA) para abrir su formulario.

3. Cambie el nombre de la versión, el campo en la parte superior del formulario. Solo se habilita la opción Guardar después de un cambio real; escribir y borrar un carácter en el contenido no es suficiente.

4. Haga clic en Guardar. No cambie nada en la sección Visibilidad. La versión conserva sus fechas de inicio y fin.

5. Revise la página pública en una ventana de incógnito y espere hasta 10 minutos. Si otro bloque sigue sin actualizarse, repita el proceso en ese bloque.

No utilice la opción Activar del menú de tres puntos en una versión programada. Esto elimina las fechas de inicio y fin de la versión, la publica inmediatamente y desactiva la versión que estaba activa. La versión desactivada sigue apareciendo como PROGRAMADA en la lista de versiones, pero ya no se muestra a los visitantes.

Notas:

En la versión ACTIVA por fecha, la opción Activar está desactivada. Esto es normal.

Al guardar, las demás versiones del mismo bloque que ya se habían iniciado se desactivan. Esto no afecta a la versión que acaba de finalizar. Si el bloque tiene una versión sin fecha utilizada como respaldo, compruébela después de guardar.