---
title: "Lección 10 - Repaso y próximos pasos"
description: "Resume el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI en un flujo continuo de Tailspin Toys. Has:

- preparado un codespace, instalado Copilot CLI, explorado el proyecto y localizado la incidencia inicial de filtrado.
- añadido valoraciones por estrellas, revisado el resultado en un navegador reenviado y combinado manualmente tu primera solicitud de incorporación de cambios.
- partido de la incidencia de filtrado, definido el enfoque en el modo Plan, desarrollado con el modo Piloto automático y revisado en el modo Interactivo.
- orientado al agente con instrucciones personalizadas y después personalizado la habilidad `quality-checks` para ejecutar pruebas unitarias, lint y comprobaciones de tipos.
- añadido el servidor de Model Context Protocol (MCP) Playwright y utilizado el navegador real para explorar el filtrado.
- creado y seleccionado un agente personalizado de control de calidad (QA) para evaluar requisitos, cobertura, resultados de habilidades y evidencia del navegador.
- revisado el cambio completo de filtrado y autorizado Agent Merge para la solicitud de filtrado.
- explorado los comandos de barra para el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Qué has entregado

El taller tiene dos hitos de PR, cada uno en su propia rama basada en `main` actualizado:

1. **Valoraciones por estrellas:** mostrar el `starRating` existente y un estado explícito «sin valorar» en las tarjetas de juegos.
2. **Filtrado y flujo de calidad:** implementar el filtrado, actualizar las instrucciones y aplicarlas a la función, personalizar el informe de `quality-checks`, crear un perfil QA e incluir las pruebas asociadas.

Desde la planificación del filtrado hasta la apertura de su PR, utilizaste la misma conversación y rama. Reunimos ese trabajo en una sola PR para agilizar el taller.

## Distintos tipos de comprobación

Comprobaste el código de varias maneras: pruebas automatizadas, inspección propia en el navegador y exploración del navegador mediante MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos e informó de los resultados en tu nuevo formato. QA reunió esos resultados con una revisión de los requisitos y la cobertura de pruebas antes de la PR.

Las pruebas añadidas deben cubrir carencias reales; una ejecución de QA que no necesite pruebas nuevas puede ser correcta. Revisa el código y la evidencia antes de autorizar la combinación y actualiza la evidencia afectada después de realizar cambios.

## Procedimientos recomendados

El contexto y las herramientas que proporcionas a Copilot determinan su trabajo. En este taller has actualizado instrucciones, personalizado una habilidad, creado un perfil QA y configurado un servidor MCP. Reutiliza estas personalizaciones en otras conversaciones y ajústalas a las necesidades de tu equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen funciones especializadas y los servidores MCP conectan herramientas externas. Revisa los cambios reales y los resultados de las herramientas, no solo el resumen del agente.

Adapta el **modo y el modelo** a la tarea. Utiliza **Plan** para reflexionar sobre un enfoque antes de desarrollar, **Interactive** para mantener el control en cambios concretos y **Autopilot** para tareas aisladas y bien definidas. Elige un modelo más rápido para modificaciones rutinarias y uno más capaz para trabajo complejo.

El contexto sigue siendo tan importante como la infraestructura. Describir claramente **qué** quieres construir, **por qué** y **cómo** cambia de manera significativa el resultado.

## Más por explorar

Ya has cubierto el flujo principal. Estas funciones más de CLI merecen una mirada:

- `/review` para pedir al agente de revisión de código que analice los cambios.
- `/rubber-duck` para razonar sobre un problema y obtener otra perspectiva.
- `/fleet` para orquestar subtareas independientes en paralelo.
- `/worktree` para aislar una tarea.
- `/delegate` para enviar una tarea al agente en la nube de Copilot.

## Próximos pasos

La mejor manera de mejorar con cualquier herramienta es seguir utilizándola. Úsala en código de producción, en proyectos personales o en la pequeña aplicación que tienes en mente desde hace años y nunca has llegado a crear. Comparte lo aprendido con tu equipo y aprende de sus experiencias. Y, como siempre, explora la documentación.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación Copilot][app] o el [taller del agente en la nube de Copilot][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
