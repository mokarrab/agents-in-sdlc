---
title: "Ejercicio 4 - Supervisión y gestión de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios pediste al agente en la nube de Copilot que asumiera tres tareas independientes para mejorar la experiencia de usuario y añadir funcionalidades. Aunque el agente está diseñado para funcionar de forma asincrónica y autónoma, supervisar esas tareas sigue siendo importante.

Hay varias herramientas disponibles para gestionar las tareas asignadas al agente en la nube, incluida la [página de agentes][agents-page] de GitHub.com. Desde este centro de control puedes ver todas las tareas de agentes con solicitudes de incorporación de cambios abiertas, explorar las operaciones realizadas e incluso orientar una sesión en curso.

En esta lección:

- explorarás la página de agentes para supervisar las tareas del agente en la nube.
- orientarás una sesión activa para solicitar una funcionalidad adicional.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo consideró que sería apropiado añadir también un modo claro. Como el trabajo ya estaba actualizando los estilos y añadiendo la función de alternancia, parecía lógico incluir ambas modalidades. Quieres orientar el trabajo del agente para que añada el modo claro además del modo de alto contraste.

## Revisar las tareas del agente en la nube de Copilot

Veamos el estado actual de todas las tareas asignadas al agente en la nube de Copilot.

1. Abre la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas en el panel principal y en el panel izquierdo. Deberías ver las tareas que has asignado a Copilot, entre ellas:
    - Actualización de la documentación del código base.
    - Generación de API para modificar juegos.
    - Añadir un modo de alto contraste al sitio web.
3. Selecciona una tarea en ejecución. Revisa las tareas realizadas por Copilot. Estas pueden incluir:
    - Crear una copia del código del repositorio.
    - Crear el entorno de Copilot.
    - Configurar servidores MCP.
    - Ejecutar los pasos necesarios para completar la tarea asignada.

> [!NOTE]
> Los pasos exactos varían según el estado del trabajo de Copilot y el enfoque que haya utilizado.

4. Observa también el panel de la solicitud de incorporación de cambios que aparece a la derecha. Permite ver la PR y los archivos modificados para una supervisión adicional.

## Orientar al agente en la nube

Ahora que has visto las tareas activas, solicita a Copilot que incluya el conmutador de modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con la adición del modo de alto contraste. El título exacto variará según el nombre utilizado por Copilot y el estado actual del trabajo.

    ![Sesión de accesibilidad en Mission control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos, hasta que indique que ha terminado la configuración y ha comenzado el trabajo.
3. En el diálogo **Steer active session while Copilot is working**, añade la siguiente indicación:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de pantalla de la tarea del agente en la nube en la página de agentes con el diálogo de orientación de la sesión activa resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar la indicación.
5. Observa cómo Copilot reconoce la indicación y la incorpora a su flujo de trabajo.

## Dejar que Copilot haga su trabajo

Igual que antes, Copilot continuará trabajando en la tarea actualizada. Incorporará la nueva solicitud a su flujo después de completar el paso concreto en el que estuviera trabajando cuando enviaste el mensaje.

Como antes, esto tardará varios minutos, así que es un buen momento para hacer una pausa y reflexionar sobre todo lo aprendido.

## Resumen y pasos siguientes

Esta lección ha explorado la página de agentes de Copilot, tu centro de control para supervisar y orientar las tareas del agente en la nube de GitHub Copilot. Desde este centro puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado e incluso redirigir tareas en curso para ajustar el alcance o proporcionar indicaciones adicionales.

Has explorado estos conceptos:

- el uso de Mission control y la página de agentes para supervisar las tareas del agente en la nube.
- la redirección de una sesión en curso para solicitar una funcionalidad adicional.

Con Copilot terminando el trabajo sobre las funciones de accesibilidad, ahora puedes dirigir tu atención a [iterar sobre las solicitudes de incorporación de cambios creadas por Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
