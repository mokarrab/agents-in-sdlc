---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisar el trabajo

A lo largo de este laboratorio has trabajado con GitHub Copilot en varias tareas orientadas a mejorar la experiencia de usuario y añadir funcionalidades. Pediste a Copilot que documentara el código, creara una función de juegos relacionados para que el equipo de diseño pudiera iterar sobre ella e implementara funciones de accesibilidad, incluidos los conmutadores de alto contraste y modo claro. Ahora explorarás los cambios de código y, si es necesario, proporcionarás comentarios a Copilot para mejorar su trabajo.

### Escenario

Como hemos señalado varias veces, los fundamentos del diseño de software y de DevOps no cambian con la incorporación de la IA generativa. Siempre debes revisar el código generado y seguir el proceso habitual de DevOps. Con esa idea, revisa las propuestas de GitHub Copilot para la documentación, la función de juegos relacionados y las funciones de accesibilidad antes de activar la revisión para el resto del equipo.

## Seguridad y el agente en la nube de GitHub Copilot

Como el agente en la nube de Copilot realiza sus tareas de forma asincrónica y sin supervisión directa, existen ciertas restricciones de seguridad para mantener la seguridad:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura únicamente a la rama que utilizará para el código.
- El agente en la nube se ejecuta dentro de GitHub Actions y crea un entorno separado y temporal en el que trabajar.
- Cualquier flujo de trabajo de GitHub Actions requiere la aprobación de una persona antes de ejecutarse.
- [El acceso a recursos externos está limitado de forma predeterminada](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisar la documentación generada

Empecemos explorando la primera solicitud de incorporación de cambios creada por el agente en la nube de GitHub Copilot: la incorporación de documentación al código. Realizarás esta tarea con la interfaz habitual de PR de GitHub.com.

> [!NOTE]
> Al explorar la PR puede aparecer un aviso indicando que GitHub Copilot está bloqueado por un firewall. Esto es **esperable**, ya que Copilot tiene un acceso limitado a los recursos externos de forma predeterminada, incluidas las llamadas a servidores MCP externos. Si lo deseas, puedes [personalizar o desactivar el firewall del agente en la nube de Copilot][agent-firewall].

1. Vuelve a tu repositorio en github.com.
2. Selecciona **Pull Requests** para abrir la lista de solicitudes de incorporación de cambios.
3. Abre la solicitud cuyo título sea similar a **Add missing documentation** o uno más específico.

> [!NOTE]
> Si Copilot sigue trabajando en la tarea, la solicitud de incorporación de cambios contendrá la marca **[WIP]**. Si ocurre, espera a que Copilot termine el trabajo. Puede tardar unos minutos, así que puedes hacer una pausa o reflexionar sobre lo aprendido hasta ahora.

4. Cuando la solicitud esté lista, selecciona la pestaña **Files changed** y revisa los cambios.

    ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Examina el código actualizado, que incluye los comentarios TSDoc recién creados y otra documentación. Los cambios exactos pueden variar.

    Mientras revisas los cambios, busca comentarios TSDoc, convenciones de TypeScript y encabezados de comentarios. Proceden de los archivos de instrucciones personalizados que revisaste al comienzo del ejercicio 2.

6. Cuando hayas revisado las actualizaciones y todo esté correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador de que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo a la espera, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos de trabajo deberían ponerse en cola en la sección de comprobaciones de la solicitud de incorporación de cambios. Si todo va bien, verás que pasan las comprobaciones del proyecto para la aplicación Astro. Esto puede tardar unos minutos.

## Solicitar cambios a GitHub Copilot

Trabajar con Copilot en una solicitud de incorporación de cambios no es una vía de sentido único. También puedes mencionar a Copilot en comentarios, como harías con otras personas del equipo, dentro de la PR o en comentarios integrados en el código. Copilot verá esos comentarios y iniciará otra sesión para atenderlos. Debido a los resultados no deterministas, no podemos ofrecerte un texto prescriptivo de lo que debes solicitar. Algunas ideas:

- Añade encabezados de comentarios al inicio de cada archivo de código con una breve descripción de su función.
- Añade comentarios TSDoc a los archivos de TypeScript y Astro.
- Crea un README con una descripción de la estructura de la aplicación Astro.

1. Añade un comentario en el que solicites un cambio en la documentación generada y menciona a **@copilot**, como harías con cualquier otra persona. Utiliza una de las ideas anteriores u otra propuesta relacionada con la documentación que quieras ver en el código base.
2. Selecciona **View Session** para observar el trabajo de Copilot. Verás cómo inicia una nueva sesión para realizar las actualizaciones.
3. Puedes seleccionar **Back to pull request** para volver a la solicitud de incorporación de cambios.

    ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot haya terminado los cambios, deberías ver una confirmación nueva en la solicitud de incorporación de cambios.
5. Selecciona la pestaña **Files changed** para revisar los cambios.

Puedes seguir iterando hasta que estés satisfecho. Después, cambia la PR de borrador a lista para revisión y combínala en la rama principal.

![Cambiar la PR a lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisar la función de juegos relacionados

Vuelve a la PR que Copilot generó para resolver la incidencia sobre la presentación de juegos relacionados en la página de detalles del juego.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la PR cuyo título sea similar a **Show related games on the game details page**.
4. Selecciona la pestaña **Files changed** para revisar el código generado.
5. Cuando hayas revisado las actualizaciones y todo esté correcto, vuelve a la pestaña **Conversation**.
6. Si algunos flujos de trabajo están a la espera de aprobación, selecciona **Approve and run workflows**.
7. Comprueba que las comprobaciones del proyecto para la aplicación Astro pasan correctamente.
8. **Opcional:** cambia a esta rama en tu codespace para realizar una prueba manual. Abre la terminal y ejecuta:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot ha creado la función de juegos relacionados. Como antes, puedes trabajar de forma iterativa con el agente en la nube para solicitar actualizaciones. Por ejemplo, puedes pedir que se ajuste cuántos juegos relacionados se muestran o que se añadan encabezados de comentarios y comentarios TSDoc.

## Revisar las funciones de accesibilidad

Por último, revisa las funciones de accesibilidad implementadas mediante el agente personalizado de accesibilidad. Esta PR debe incluir tanto el modo de alto contraste asignado en el ejercicio 3 como el modo claro solicitado en Mission control en el ejercicio 4.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la PR cuyo título sea similar a **Add high contrast mode to website**.
4. Selecciona la pestaña **Files changed** y revisa el código generado.
5. Revisa la implementación prestando especial atención a:
   - Los componentes de interfaz del conmutador entre modos.
   - El uso de almacenamiento local para conservar las preferencias de usuario.
   - Los cambios de CSS o estilos para los modos de alto contraste y claro.
   - Los atributos de accesibilidad, como las etiquetas ARIA y la navegación con teclado.
   - El código JavaScript/TypeScript que gestiona el cambio de modo.

Puedes iterar hasta que estés satisfecho y solicitar mejoras a través de comentarios dirigidos a `@copilot`.

## Ejercicio opcional: sigue delegando

El agente en la nube funciona mejor cuando puedes entregar elementos reales de la lista de pendientes y dedicarte a otras tareas. Para crear ese hábito, registra algunas incidencias adicionales y asígnalas a Copilot. Algunas ideas:

- Crea un formulario de interés de respaldo en la página de detalles del juego.
- Implementa la paginación en la página de lista de juegos.
- Añade validación de entrada y gestión de errores a los ayudantes de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. A lo largo de estas lecciones:

- **Has inspeccionado los archivos de instrucciones personalizadas** incluidos en este repositorio para ver su efecto en el resultado del agente en la nube.
- **Has asignado incidencias al agente en la nube de Copilot** y has observado cómo configura el entorno, planifica y ejecuta las tareas de forma asincrónica.
- **Has creado y utilizado un agente personalizado** para la accesibilidad, añadiendo conmutadores de alto contraste y modo claro.
- **Has utilizado la página de agentes de Copilot como Mission control** para supervisar y orientar la sesión de accesibilidad.
- **Has revisado e iterado sobre las solicitudes de incorporación de cambios del agente en la nube**, mencionando a `@copilot` para solicitar cambios y aprobar flujos de trabajo.

## Revisión y pasos siguientes

Has completado el recorrido del agente en la nube. Si quieres seguir explorando, los demás recorridos complementan lo practicado aquí:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: explora el modo agente de Copilot Chat y la integración MCP directamente desde el IDE.
- 💻 **[Recorrido de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Piloto automático, habilidades de agente, un agente personalizado QA, Playwright MCP, Agent Merge y un puente opcional `/delegate` hacia el agente en la nube.

En tu propio repositorio, prueba estas ideas:

- Asigna una incidencia de refactorización o cobertura de pruebas al agente en la nube.
- Crea un agente personalizado para otro ámbito.
- Configura `copilot-setup-steps.yml` para una pila tecnológica diferente.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Procedimientos recomendados del flujo de configuración del agente en la nube][cloud-agent-best-practices]
- [Configurar el firewall del agente en la nube][agent-firewall]

---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
