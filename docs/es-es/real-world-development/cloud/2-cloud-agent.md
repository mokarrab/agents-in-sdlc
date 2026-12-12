---
title: "Ejercicio 2 - Agente en la nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Son pocas, si acaso alguna, las organizaciones que no tengan problemas de deuda técnica. Puede tratarse de vulnerabilidades de seguridad sin resolver, código heredado que necesita actualizaciones o solicitudes de funciones que llevan tiempo en la lista de pendientes porque no había tiempo para implementarlas. El agente en la nube de GitHub Copilot está diseñado para realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando el agente termina, genera una solicitud de incorporación de cambios en borrador lista para que una persona desarrolladora la revise. Esto permite delegar tareas tediosas y acelerar el desarrollo, además de liberar tiempo para tareas de mayor alcance.

Explorarás los siguientes aspectos con el agente en la nube de Copilot:

- personalización del entorno para generar código.
- seguridad de las operaciones.
- importancia de definir correctamente el alcance de las incidencias.
- asignación de incidencias a Copilot.

## Escenarios

Tailspin Toys quiere reducir parte de su deuda técnica. Las personas contratistas que crearon la primera versión del sitio dejaron la documentación en un estado poco adecuado: en realidad, apenas existe. Como primer paso, quieren añadir comentarios de documentación TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quiere que la página de detalles de cada juego muestre otros juegos relacionados, es decir, títulos de la misma categoría, para que las personas puedan seguir navegando. No necesitan una implementación pulida todavía; solo quieren algo que puedan utilizar para probar la aceptación de la experiencia de usuario. Esto es actualmente un bloqueo, aunque hay otras incidencias de mayor prioridad en este momento.

Ambas tareas pueden pasar fácilmente a una prioridad baja y son buenas candidatas para asignarlas al agente en la nube de Copilot. Este podrá trabajar en ellas de forma asincrónica, mientras tú te centras en otras tareas y después revisas su trabajo.

## Introducción al agente en la nube de GitHub Copilot

El [agente en la nube de GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, de forma similar a una persona desarrolladora. Como al trabajar con una persona, se puede hacer de varias maneras, por ejemplo [asignando una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Al asignarla, Copilot crea una solicitud de incorporación de cambios en borrador para seguir el progreso, configura un entorno y comienza a trabajar. Puedes consultar la sesión mientras está activa o después de finalizar. Cuando esté listo para que revises la solución propuesta, te mencionará en la solicitud de incorporación de cambios.

## Importancia de las instrucciones con alcance claro

No hay magia en GitHub Copilot: no puedes omitir el razonamiento previo. Incluso las operaciones aparentemente sencillas tienen complejidad cuando se examinan a fondo, así que [ten cuidado al definir el alcance de las tareas para el agente en la nube][cloud-agent-best-practices]. Trátalo como a una persona que trabaja contigo: procede por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian por el uso de IA generativa.

## Instrucciones personalizadas en este repositorio

Los ejercicios anteriores presentaron las instrucciones personalizadas y cómo orientan a Copilot. Si ya has realizado el ejercicio práctico de instrucciones personalizadas, habrás visto `.github/copilot-instructions.md` en acción; si no, este es un buen momento para echarle un vistazo. Antes de asignar trabajo al agente en la nube, realiza una lectura de los archivos de instrucciones incluidos en el repositorio para reconocer su efecto posteriormente.

Abre los siguientes archivos en la interfaz web de GitHub de tu repositorio o en un codespace:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las expectativas sobre convenciones de TypeScript y comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que limita estas instrucciones a los archivos `**/*.test.ts`.

Al asignar la incidencia `Code lacks documentation` al agente en la nube en la siguiente sección, observa la solicitud de incorporación de cambios resultante para identificar comentarios TSDoc, convenciones de TypeScript y encabezados de comentarios.

## Configurar el entorno de desarrollo del agente en la nube

Crear código, independientemente de quién participe, normalmente requiere un entorno concreto y scripts de configuración para asegurarse de que todo esté preparado. Lo mismo ocurre al asignar tareas a Copilot, que las realiza de manera similar a una persona ingeniera de software.

El agente en la nube utiliza [GitHub Actions][github-actions] como entorno de trabajo. Puedes personalizarlo creando un [flujo de trabajo de configuración especial][setup-workflow] en `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de que Copilot empiece. Así tendrá acceso a las herramientas y dependencias necesarias. El laboratorio ya lo ha preconfigurado para facilitar el flujo:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Set up the database
        run: npm run db:setup
```

Se parece a cualquier otro archivo de flujo de trabajo de GitHub Actions, pero tiene varios puntos clave:

- Contiene un único trabajo llamado `copilot-setup-steps`.
- Este trabajo se ejecuta en GitHub Actions antes de que Copilot comience a trabajar en la solicitud de incorporación de cambios.
- El desencadenador `workflow_dispatch` permite ejecutar el flujo de trabajo manualmente desde la pestaña **Actions** del repositorio.

## Añadir documentación

Aunque todo el mundo entiende la importancia de la documentación, muchos proyectos tienen información desactualizada o carecen de ella por completo. Este es el tipo de deuda técnica que suele quedar sin atender y que ralentiza la productividad y dificulta el mantenimiento del código o la incorporación de personas nuevas al equipo. Por suerte, Copilot destaca creando documentación, por lo que esta incidencia es adecuada para el agente en la nube.

1. Abre tu repositorio en github.com en una pestaña nueva.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el diálogo de creación de incidencias.
4. Selecciona **Blank issue**.
5. Establece el **Title** como `Code lacks documentation`.
6. Establece la **Description** como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecciona **Create** para crear la incidencia.
8. En la parte derecha, selecciona **Assign to Copilot**.

    ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.
10. Selecciona la pestaña **Pull Requests**.
11. Abre la solicitud creada, cuyo título será algo similar a `[WIP]: Code lacks documentation`.
12. Después de unos minutos, Copilot habrá creado una lista de tareas.

> [!NOTE]
> Puede tardar varios minutos en aparecer la lista de tareas de Copilot. Copilot está creando el entorno, analizando el proyecto y determinando el mejor enfoque.

13. Revisa la lista y las tareas que va a completar.
14. Desplázate por la cronología de la solicitud de incorporación de cambios. Deberías ver una actualización que indica que Copilot ha comenzado a trabajar.
15. Selecciona **View session**.

    ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Puede ser necesario actualizar la ventana para ver el indicador actualizado.

16. Observa que puedes desplazarte por la sesión en directo y cómo Copilot resuelve el problema: explora el código, comprende su estado, pausa para planificar y crea código.

Esto tardará varios minutos. Uno de los objetivos principales del agente en la nube es permitirle trabajar de forma asincrónica y liberar tiempo para otras tareas. Vamos a aprovechar esa característica asignando otra tarea y después creando una función en la aplicación.

## Añadir una sección de juegos relacionados

Como hemos señalado, una de las grandes ventajas del agente en la nube es la capacidad de dividir el trabajo. Aunque añadir una sección de juegos relacionados no necesariamente tarde mucho, ese tiempo podría utilizarse para otras tareas. ¡Asignalá al agente en la nube!

1. Vuelve a tu repositorio en github.com.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue**.
4. Selecciona **Blank issue**.
5. Establece el **Title** como: `Show related games on the game details page`.
6. Establece la **Description** como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. Selecciona **Create**.
8. En la parte derecha, selecciona **Assign to Copilot**.

    ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

Poco después deberías ver 👀 en el primer comentario de la incidencia, lo que indica que Copilot está trabajando.

![Copilot utiliza el emoji de ojos para indicar que está trabajando](../../../_images/ex4-issue-eyes-emoji.png)

Copilot empieza a trabajar en tu segunda solicitud. El agente en la nube funciona de forma similar a una persona ingeniera de software, así que no tienes que supervisarlo continuamente; puedes revisar su trabajo una vez completado.

## Resumen y pasos siguientes

Esta lección ha explorado el [agente en la nube de GitHub Copilot][copilot-agents]. Con el agente en la nube puedes asignar incidencias a Copilot para que las realice de forma asincrónica y resolver deuda técnica, crear funciones o migrar código entre frameworks.

Has explorado:

- personalización del entorno para generar código.
- seguridad de las operaciones.
- importancia de definir correctamente el alcance de las incidencias.
- asignación de incidencias a Copilot.

Ahora puedes dirigir tu atención a la creación y uso de agentes personalizados. [El agente en la nube también puede utilizar servidores MCP][cloud-agent-mcp] y dispone de instrucciones personalizadas, que ya hemos explorado.

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[github-actions]: https://docs.github.com/actions
