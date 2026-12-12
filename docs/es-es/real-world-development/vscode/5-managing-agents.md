---
title: "Ejercicio 5 - Supervisión y gestión de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando activas el modo agente de GitHub Copilot, trabaja de forma autónoma: explora el código, propone cambios, edita archivos y ejecuta comandos. Como ese trabajo se realiza en tu equipo en tiempo real, Copilot Chat en VS Code muestra cada llamada a herramientas y cada modificación de archivo a medida que ocurre. Puedes revisar cada diff, aceptar o rechazar cambios individuales y orientar la conversación con indicaciones de seguimiento.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad en tiempo real.
- revisarás y aceptarás las modificaciones propuestas.
- orientarás al agente durante la sesión para añadir un conmutador de modo claro junto al modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad utilizado en el [ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras avanza el trabajo, el equipo de diseño solicita una función adicional: también quieren un conmutador de modo claro para las personas que encuentren demasiado oscuro el tema predeterminado. En lugar de comenzar una conversación nueva desde cero, orientarás la sesión existente para ampliar el trabajo.

## Supervisar el progreso de Copilot

La vista de Copilot Chat muestra cada paso del agente: archivos que lee, comandos que ejecuta y modificaciones que propone. Cada modificación aparece integrada en el chat con un diff y controles **Keep** / **Undo**.

1. Vuelve a la vista de Copilot Chat del ejercicio 4.
2. Mientras trabaja el agente, desplázate por el chat para ver cómo se realizan las llamadas a herramientas. Verás lecturas de archivos, modificaciones y posibles comandos de terminal.
3. Cuando el agente proponga modificar un archivo, aparecerá un diff:
    - Selecciona **Keep** para aceptar el cambio.
    - Selecciona **Undo** para revertirlo y dejar que el agente lo vuelva a intentar.
4. También puedes abrir el indicador **Files changed**, situado arriba del chat, para ver todos los archivos modificados durante esta sesión.

> [!NOTE]
> Si una llamada a una herramienta solicita permiso —por ejemplo, para ejecutar un comando de terminal—, el agente se detendrá y mostrará un aviso **Allow**. Aprueba solo los comandos que consideres adecuados.

5. Espera a que el agente termine de implementar el modo de alto contraste. Deberías ver un mensaje final que resuma los cambios realizados.

## Orientar al agente para añadir el modo claro

Ahora que el modo de alto contraste está listo, ampliarás la misma conversación para añadir un conmutador de modo claro. Como continúas con la misma sesión, el agente conserva el contexto anterior, incluidos los componentes modificados, el enfoque de estilos y el patrón de almacenamiento local.

1. En el campo de Copilot Chat, envía esta indicación de seguimiento:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. El agente continuará desde el punto actual, explorará los cambios ya realizados y propondrá modificaciones para el modo claro.
3. Revisa cada modificación según aparezca, igual que hiciste con el modo de alto contraste. Utiliza **Keep** o **Undo** en cada diff.
4. Si el agente toma una dirección que no deseas —por ejemplo, intenta refactorizar la interfaz del conmutador de una manera que no te gusta— puedes detenerlo con el botón **Stop** junto al campo de chat y enviar una indicación aclaratoria.

> [!TIP]
> Orientar una sesión en curso es más rápido que empezar de cero. Utiliza indicaciones de seguimiento para solicitar ajustes («simplifica el CSS usando variables CSS en lugar de duplicar selectores»), corregir el rumbo («no añadas un tercer conmutador; integra el modo claro en el panel de configuración existente») o ampliar el alcance («añade también atajos de teclado para ambos conmutadores»).

## Revisar el conjunto de trabajo

Antes de confirmar el trabajo, revisa rápidamente todo lo que el agente ha tocado.

1. Abre la vista **Source Control** en VS Code.
2. Revisa la lista completa de archivos modificados. Deberías ver cambios en componentes de Astro, estilos y posibles pruebas relacionadas.
3. Abre algunos archivos modificados y revisa los diffs. Confirma que se reflejan los patrones de accesibilidad del agente personalizado: atributos ARIA, navegación con teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés satisfecho, prepara y confirma los cambios desde el panel Source Control. Los publicarás en la [siguiente lección][next-lesson].

## Resumen y pasos siguientes

Has utilizado el modo agente de Copilot Chat para supervisar y orientar una sesión en curso: revisaste cada modificación de archivo, aceptaste o rechazaste cambios y enviaste indicaciones de seguimiento para ampliar el trabajo sin perder contexto.

En esta lección has explorado:

- la supervisión del trabajo de un agente en tiempo real.
- la aceptación y el rechazo de modificaciones individuales.
- la orientación de una sesión activa mediante indicaciones de seguimiento.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como solicitud de incorporación de cambios y revisarás los cambios que el agente personalizado local ha producido a lo largo del laboratorio.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
