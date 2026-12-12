---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora los comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente trabajo a la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como cualquier buena herramienta de línea de comandos, GitHub Copilot CLI incluye muchos comandos de barra para interactuar con él. Estos comandos muestran funcionalidades avanzadas, información interna y opciones adicionales de configuración. Ya has utilizado comandos como `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Exploremos algunos otros útiles.

En esta lección:

- utilizarás `/context` y `/compact` para ver cómo Copilot gestiona el contexto de la conversación.
- utilizarás `/model` para conocer los modelos disponibles.
- aprenderás cómo `/share` puede exportar o compartir una sesión.
- explorarás comandos opcionales para trabajo paralelo, worktrees y delegación al agente en la nube.

## Escenario

Ya has cerrado el flujo principal de CLI. Ahora veremos algunas funciones adicionales: gestión del contexto, cambio de modelo, uso compartido de sesiones y delegación opcional al [agente en la nube de Copilot][about-cloud-agent].

## Explorar el contexto de Copilot CLI

Al trabajar en tareas mayores o más complejas, puede que alcances el tamaño máximo de la ventana de contexto del modelo. Copilot CLI compacta automáticamente la conversación cuando es necesario, y tú puedes inspeccionarla o compactarla con comandos de barra.

1. Vuelve a tu codespace e inicia Copilot CLI desde la raíz del repositorio si aún no está abierto.
2. Introduce:

   ```plaintext
   /context
   ```

3. Observa el modelo, el uso actual de tokens y cómo se divide el contexto entre instrucciones del sistema, herramientas, mensajes y espacio libre.
4. Compacta la conversación:

   ```plaintext
   /compact
   ```

5. Vuelve a introducir `/context` y compara el resultado. Puede que no haya un cambio drástico si la conversación ya era pequeña.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto cuando se llena la ventana. Utiliza `/compact` cuando quieras elegir el momento. Utiliza `/clear` o `/new` si cambias a una tarea distinta y quieres una conversación nueva.

## Elegir el modelo

Los distintos modelos tienen fortalezas diferentes y las personas desarrolladoras tienen preferencias distintas. Copilot CLI permite mostrar y seleccionar el modelo que quieres utilizar.

1. Introduce:

   ```plaintext
   /model
   ```

2. Explora los modelos disponibles y la información de uso.
3. Mantén el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Compartir una sesión

Trabajar en equipo y compartir lo aprendido ayuda a mejorar el uso de las herramientas de IA. El comando `/share` puede exportar una sesión a un archivo Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share` disponibles en tu versión instalada.
2. Si quieres compartir esta sesión, elige el destino adecuado, por ejemplo `/share file` para una exportación local a Markdown.
3. Revisa el contenido exportado antes de enviarlo a alguien o publicarlo. Las exportaciones de sesiones pueden incluir indicaciones, respuestas y detalles del proyecto.

Publicar un enlace o gist es opcional. No publiques contenido del repositorio o de la conversación que tu equipo no tenga previsto compartir.

## Opcional: ampliar el trabajo o delegar

El taller principal está completo. Copilot CLI también proporciona comandos para tareas mayores:

- `/fleet` puede dividir subtareas independientes entre subagentes y ejecutarlas en paralelo.
- `/worktree` puede crear un worktree aislado de Git para una tarea independiente.
- `/delegate` puede enviar una tarea al agente en la nube de Copilot, que trabaja de forma asincrónica y puede abrir una solicitud de incorporación de cambios.

Estos comandos son opcionales porque pueden crear worktrees adicionales o trabajo remoto. Antes de utilizarlos, inicia una tarea nueva y bien delimitada y revisa el resultado mediante el flujo normal. Si quieres profundizar en el trabajo asincrónico con agentes, continúa con el [taller del agente en la nube][cloud-workshop].

## Resumen y pasos siguientes

El uso de comandos de barra en Copilot CLI te permite configurarlo, compartir sesiones y ver qué ocurre en segundo plano. En esta lección:

- has utilizado `/context` y `/compact` para explorar cómo Copilot gestiona el contexto de la conversación.
- has utilizado `/model` para explorar los modelos disponibles.
- has aprendido cómo `/share` puede exportar o compartir una sesión.
- has explorado comandos opcionales para trabajo paralelo, worktrees y delegación al agente en la nube.

Hay más comandos de barra disponibles y mucho que explorar con Copilot CLI. Cerremos el recorrido [revisando lo aprendido][next-lesson] y los próximos pasos para seguir aprendiendo.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca del agente en la nube de Copilot][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
