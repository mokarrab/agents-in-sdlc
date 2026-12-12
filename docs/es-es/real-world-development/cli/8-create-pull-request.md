---
title: "Lección 8 - Crear y combinar la PR de la función"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil QA y las pruebas, después crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones, la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Es el momento de revisarlos juntos y abrir una solicitud de incorporación de cambios. Ya combinaste tú la PR de valoraciones por estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente dividiríamos la función, las instrucciones, la actualización de la habilidad y el agente QA en varias PR. Para agilizar el taller, hemos mantenido todo el flujo de filtrado y calidad en una conversación y una rama, con todo ese trabajo incluido en esta PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación.
- inspeccionarás el cambio completo de la función y la evidencia de comprobación.
- crearás la PR del filtrado.
- habilitarás Agent Merge solo después de la revisión y confirmarás que se ha combinado la PR.

## Escenario

A lo largo del flujo de filtrado has utilizado Copilot para planificar, implementar y verificar una función. Tailspin Toys quiere automatizar el trabajo restante de la PR sin dejar de mantener la autorización de combinación bajo el control de la persona desarrolladora.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo necesario para integrar una solicitud de incorporación de cambios. Al habilitarlo, Copilot trabaja en los elementos que bloquean la PR —corrige las comprobaciones de integración continua fallidas, responde a comentarios de revisión y vuelve a aplicar el rebase cuando sea necesario— y después habilita la combinación automática cuando el repositorio lo permite.

Hasta ahora has seleccionado tú **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide si está listo antes de habilitarlo.

## Utilizar Agent Merge para gestionar la PR

Con todo el código creado, revisémoslo conjuntamente, creemos la PR y permitamos que Agent Merge gestione el resto del proceso.

1. Vuelve a tu codespace.
2. Abre el diálogo del agente mediante `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una PR nueva mediante el comando `/pr create`.
5. Activa Agent Merge mediante `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo se complete correctamente, realizará la combinación.
7. Comprueba que aparece un mensaje de Copilot similar a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita aprobaciones obligatorias, protecciones de rama, colas de combinación, configuración del repositorio ni permisos faltantes. Si queda bloqueado, lee el motivo indicado y completa tú la combinación revisada cuando el repositorio lo permita.

## Resumen y pasos siguientes

Has automatizado varias partes del proceso de desarrollo, incluida la generación de código, las pruebas y la validación, y ahora el proceso de solicitud de incorporación de cambios. Has:

- aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación.
- inspeccionado el cambio completo de la función y la evidencia de comprobación.
- creado la PR del filtrado.
- habilitado Agent Merge después de la revisión y confirmado que se combinó la PR.

Ahora, [explora otros comandos de barra útiles de Copilot CLI][next-lesson] para el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
