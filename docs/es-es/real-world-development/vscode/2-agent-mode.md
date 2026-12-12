---
title: "Ejercicio 2 - Añadir nueva funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso las actualizaciones más sencillas de una aplicación suelen requerir cambios en varios archivos y operaciones como ejecutar pruebas. Como persona desarrolladora, el flujo habitual implica localizar los archivos necesarios, realizar cambios, ejecutar pruebas, depurar, descubrir qué archivo falta, hacer otra actualización… y así sucesivamente.

Aquí es donde entra en juego el modo agente de Copilot.

El modo agente está diseñado para actuar con mayor autonomía en el IDE. Se comporta de forma similar a una persona desarrolladora: comienza explorando la estructura del proyecto, realiza las modificaciones necesarias, ejecuta tareas como pruebas y corrige automáticamente los errores detectados. Exploremos cómo utilizarlo para introducir una nueva funcionalidad en el sitio.

> [!NOTE]
> Aunque los nombres sean similares, el modo agente y el agente en la nube están diseñados para experiencias distintas. El modo agente realiza las tareas en el IDE y permite ciclos rápidos de feedback e interacción. El agente en la nube funciona como una persona compañera de programación, trabaja de forma asincrónica y interactúa mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás:

- cómo el modo agente de Copilot puede explorar el proyecto, identificar archivos pertinentes y realizar cambios coordinados.
- cómo GitHub Copilot puede implementar funciones nuevas en toda la interfaz y la capa de datos.
- cómo revisar los cambios y las pruebas generados por el modo agente antes de integrarlos en el código.

## Escenario

A medida que crece la lista de juegos, quieres permitir que las personas filtren por categoría y editorial. Ya has añadido el ayudante de editoriales en el ejercicio anterior y ahora completarás el resto del trabajo de la capa de datos, la interfaz y las pruebas con el modo agente.

## Ejecutar el sitio de Tailspin Toys

Antes de realizar cambios, exploremos el sitio para comprender su funcionamiento actual.

Tailspin Toys es una plataforma de financiación colectiva para juegos de mesa con temática de desarrollo. Permite mostrar una lista de juegos y detalles sobre ellos. El sitio es una única aplicación Astro que convierte sus páginas en HTML estático durante la compilación. Las páginas consultan directamente una base de datos SQLite local en el frontmatter mediante Drizzle ORM. No existe una API de backend independiente ni un framework de interfaz cliente. Los ayudantes reutilizables de acceso a datos están en `src/lib/` y la interactividad se añade con un pequeño script de Astro con ámbito limitado que utiliza APIs estándar del DOM.

### Iniciar el sitio

Para facilitar la ejecución, se proporciona una tarea `npm run dev` que inicia el servidor único de desarrollo de Astro:

1. Vuelve a tu codespace. Deberías haber vuelto a `main` después del ejercicio anterior.
2. Abre un terminal nuevo dentro del codespace pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y cambia a una rama nueva para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Ejecuta:

   ```bash
   npm run dev
   ```

   Cuando el servidor de Astro esté listo, verás un aviso similar a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un diálogo para abrir el navegador en `http://localhost:4321`, ciérralo seleccionando la **x**.

5. Abre el sitio manteniendo pulsadas <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la dirección `http://localhost:4321` en el terminal.

> [!NOTE]
> En un codespace, al seleccionar el enlace de localhost desde la terminal, se redirigirá automáticamente a `https://<nombre-del-codespace>-4321.app.github.dev/`. Este túnel privado conduce al servidor alojado en el codespace.

### Explorar el sitio

Con el sitio en ejecución, puedes explorar sus funciones principales:

- **Página principal**: muestra una lista de juegos de mesa con títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, se abre una página con más información: título, descripción, editorial y categoría.

## Explorar la lista de pendientes con Copilot

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de comenzar los ejercicios siguientes, vuelve al codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia.

La implementación inicial funciona, pero queremos ampliarla con nuevas capacidades. Empecemos revisando la lista de pendientes. Al crear el proyecto a partir de la plantilla, se generaron incidencias automáticamente; pide a GitHub Copilot que las muestre.

1. Selecciona **Agent** en el selector de agentes de la vista de chat. El agente **Agent** planifica e implementa cambios de forma autónoma, ejecuta comandos y utiliza herramientas.

   ![Captura del selector de agentes en la vista de chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** entre los modelos disponibles.

> [!CAUTION]
> Los autores no indican preferencia por ningún modelo. Para crear este taller se utilizó Claude Sonnet 4.5, por lo que se incluye en las instrucciones. Las sugerencias deberían ser suficientemente coherentes, aunque las respuestas pueden variar porque los LLM no son deterministas.

> [!NOTE]
> Por la naturaleza probabilística de los LLM, Copilot puede utilizar un comando MCP distinto y aun así completar la tarea.

3. Pregunta a Copilot por la lista de pendientes enviando:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para ejecutar el comando que lista las incidencias.
5. Revisa la lista generada.

Observa cómo Copilot incluso prioriza los elementos según su utilidad para las personas usuarias.

## Revisar los archivos de instrucciones

Antes de pedir al agente que genere el código, conviene revisar los archivos de instrucciones que proporcionarán contexto. Aprovecharás el archivo de [interfaz de usuario (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que explica cómo añadir funcionalidad al sitio.

1. En el codespace, abre `.github/instructions/ui.instructions.md`.
2. Observa la orientación general:
   - Descripción de la arquitectura.
   - Principios de diseño de componentes, capacidad de prueba y accesibilidad.
   - Enlaces a instrucciones específicas para distintos tipos de archivo, como Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones permiten referenciar otros archivos de instrucciones y archivos del proyecto. Las rutas son relativas a la ubicación del archivo de instrucciones. Así pueden reutilizarse y dividirse conjuntos complejos en partes manejables.

## Implementar la funcionalidad de filtrado

Para completar el filtrado se requieren al menos tres cambios:

- Añadir o mejorar la lógica de filtrado restante en la capa de datos (`src/lib/`).
- Añadir o actualizar las pruebas del comportamiento de filtrado.
- Actualizar la página de listado de juegos para incorporar la interfaz de filtrado.

Además, las pruebas deben ejecutarse y pasar antes de integrar el trabajo. ¡El modo agente puede realizar estas tareas!

1. Puedes continuar en la conversación actual o iniciar una nueva seleccionando **New Chat**.
2. Selecciona **Add Context**, **Instructions** y el archivo `ui`.

   ![Captura de ejemplo de selección del archivo de instrucciones de interfaz](../../../_images/ex3-select-instructions-file.png)

3. Confirma que **Agent** sigue seleccionado en el selector de agentes.

   ![Captura del selector de agentes en la vista de chat](../../../_images/shared-chat-mode-selector.png)

4. Confirma que **Claude Sonnet 4.5** sigue seleccionado.
5. Pide a Copilot que implemente la función según la incidencia del backlog:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot comienza explorando el proyecto y localizando los archivos asociados. Después modificará los archivos y ejecutará las pruebas.

   ![Captura de Copilot explorando los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot realizará varias tareas, como explorar el proyecto, modificar archivos y ejecutar pruebas. Puede tardar varios minutos. Cuando esté trabajando, pueden aparecer botones **Keep** y **Undo** en el editor. Cuando termine, tendrás una opción para conservar o deshacer todos los cambios.

7. Cuando Copilot te lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Captura del cuadro de Copilot Chat que pide confirmar la ejecución de pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Puede haber pausas o fallos temporales en las pruebas. ¡Es normal! Copilot alternará entre generar código y ejecutar pruebas hasta completar la tarea sin errores.

   ![Captura de una sesión completa de Copilot en modo agente](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Revisa el código generado para detectar posibles problemas.

> [!CAUTION]
> Es siempre importante revisar el código generado por Copilot o cualquier herramienta de IA.

10. Vuelve al navegador con el sitio en ejecución y prueba la nueva funcionalidad.
11. Cuando hayas confirmado el funcionamiento y revisado el código, selecciona **Keep** en Copilot Chat.

## Resumen y pasos siguientes

¡Enhorabuena! En este ejercicio has explorado cómo utilizar el modo agente de GitHub Copilot para añadir capacidades al sitio Tailspin Toys. Has aprendido:

- cómo el modo agente implementa funciones en la interfaz y la capa de datos.
- cómo puede explorar el proyecto, localizar archivos y realizar cambios coordinados.
- cómo revisar los cambios y las pruebas antes de integrarlos en el código.

Ahora [prueba la función con el servidor MCP de Playwright][next-lesson] y abre una solicitud de incorporación de cambios.

### Ejercicio opcional: implementar paginación

A medida que crece la lista de juegos, puede ser necesario habilitar la paginación. Utilizando lo aprendido, pide a Copilot que implemente la paginación.

- Sigue las prácticas existentes y utiliza los archivos de instrucciones.
- Decide si permitirás elegir el tamaño de página o lo fijarás de forma predeterminada.
- Proporciona a Copilot una indicación clara y suficiente contexto.
- Puede que tengas que iterar con Copilot y proporcionar más contexto.

## Recursos

- [Modos Ask, Edit y Agent de Copilot: qué hacen y cuándo utilizarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
