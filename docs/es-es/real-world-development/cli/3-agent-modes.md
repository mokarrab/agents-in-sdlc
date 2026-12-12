---
title: "Lección 3 - Modos de agente: Plan y Piloto automático"
description: "Utiliza Plan para acordar un enfoque, Piloto automático para desarrollar el filtrado a partir de una incidencia y el modo Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Comenzamos añadiendo una función pequeña al proyecto. Sin embargo, los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para integrarse con el flujo de trabajo existente de una organización y garantizar que construyamos las cosas correctas de la forma adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso típico de desarrollo dirigido por agentes: comenzarás con una incidencia para generar una función nueva, garantizarás que el código sea válido, comprobarás que la función se comporta como se espera y terminarás combinándola en el proyecto.

> [!NOTE]
> Utilizarás la misma conversación y rama mientras avanzas por el flujo de trabajo de la función. Normalmente tendrías ramas o solicitudes de incorporación de cambios distintas para los diferentes tipos de archivo, pero aquí tomamos un atajo para centrarnos en los conceptos principales.

En esta lección:

- iniciarás una conversación nueva de Copilot a partir de una incidencia de GitHub.
- definirás los requisitos en el modo Plan.
- implementarás la función con el modo Piloto automático.
- revisarás el código.
- validarás la función manualmente en un navegador reenviado.

A medida que avances con esta función, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás la validación MCP, crearás un agente QA y abrirás la solicitud de incorporación de cambios de la función.

## Escenario

El catálogo de Tailspin Toys crece y las personas visitantes necesitan restringir los juegos por categoría y editorial. La incidencia de la lista de pendientes describe la función, pero detalles como la combinación de categorías requieren acuerdo antes de programar. Utilizarás el modo Plan para resolver esas decisiones y después autorizarás una implementación acotada con Piloto automático.

## Contexto

La incorporación de agentes de programación con IA al flujo de desarrollo no cambia los fundamentos. Si acaso, los hace aún más importantes. La mayoría de las personas desarrolladoras siguen un flujo parecido a este:

1. Partir de una incidencia registrada que describa el trabajo.
2. Crear un plan de lo que hay que construir.
3. Construir y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios (PR).
7. Cuando el código haya sido revisado y el proceso de integración continua se haya completado, combinar el código.

> [!NOTE]
> Según el equipo y la organización, los detalles exactos pueden variar. Pero la mayoría serán una variación del proceso anterior.

Al seguir este enfoque estándar, te aseguras de que el código generado por IA cumple los requisitos establecidos y pasa por el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre los modos:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tus comentarios antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas y itera hasta completar la tarea.

Comienza en el modo Plan, revisa el plan y, después, utiliza Piloto automático para implementarlo.

## Empezar desde la incidencia

Antes de comenzar el trabajo de filtrado, vuelve a tu codespace y asegúrate de que el repositorio y el terminal estén listos.

1. Vuelve a tu codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que la PR de valoraciones por estrellas está combinada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Utiliza las teclas de dirección para destacar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia a la indicación y volver a la pestaña **Session**.

Observa que la indicación comienza ahora por `#7` (o un número similar). El carácter `#` permite incorporar una incidencia o solicitud de incorporación de cambios de GitHub al contexto.

## Planificar la función de filtrado

Planificar te permite definir el enfoque para implementar una función o realizar tareas antes de entregarla a Copilot. Es recomendable dedicar tiempo a planificar cualquier tarea compleja. Cambia al modo Plan y pide a Copilot que cree el plan.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador de modo situado debajo de la indicación muestra **Plan**.
2. Después de la referencia a la incidencia añadida en el paso anterior, introduce la siguiente indicación:

   ```plaintext
   Create a plan for implementing this feature.
   ```

¡Copilot comenzará a crear el plan! Primero explorará el proyecto y después determinará el mejor enfoque.

3. A lo largo del proceso, Copilot puede hacerte preguntas sobre cómo deben funcionar las capacidades de filtrado. Respóndelas según tus preferencias. ¡No hay respuestas incorrectas!
4. Cuando el plan esté completo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandirlo.
5. Desplázate hacia arriba y abajo para revisar el plan.
6. Pide a Copilot que revise cualquier parte del plan que no coincida con tus decisiones.

## Aprobar Piloto automático

Con el plan escrito y revisado, ¡ha llegado el momento de implementarlo! Permite que Copilot haga el trabajo mediante Piloto automático.

Piloto automático permitirá a Copilot iterar sobre el problema hasta considerar que está completo.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción con una etiqueta similar en la versión instalada.
2. Confirma que el indicador de modo situado debajo de la indicación muestra **Autopilot**.
3. Observa cómo Copilot itera sobre el plan establecido, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot informa de que faltan dependencias o existe un conflicto de puertos, resuelve el problema de configuración antes de considerar completas las comprobaciones.

## Revisar y verificar la implementación

Una vez generado el código, debe revisarse antes de combinarlo, igual que cualquier otro código. Revisemos el código y ejecutemos el sitio para comprobar que todo tenga el aspecto adecuado.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactive. Confirma que el indicador ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` y revisa la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Cuando hayas revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva los fallos.

## Explorar la nueva funcionalidad

El código parece correcto, ¿pero se ejecuta? Iniciemos la aplicación como antes y abramos el sitio mediante el puerto reenviado de Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, el filtrado por editorial y las combinaciones acordadas en el plan.
4. Confirma que el restablecimiento y el comportamiento sin resultados coinciden con la incidencia y tus decisiones.
5. Vuelve a tu codespace y pide a Copilot que detenga el servidor de desarrollo iniciado.

## Resumen y pasos siguientes

Has utilizado distintos modos de conversación para crear y revisar una función. En esta lección:

- has iniciado una conversación nueva de Copilot a partir de una incidencia de GitHub.
- has definido los requisitos en el modo Plan.
- has implementado la función con el modo Piloto automático.
- has revisado el código.
- has validado la función manualmente en un navegador reenviado.

A continuación, profundizaremos un poco más en cómo se genera el código y nos aseguraremos de que sigue las prácticas documentadas mediante las [instrucciones personalizadas][next-lesson].

## Recursos

- [Piloto automático en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
