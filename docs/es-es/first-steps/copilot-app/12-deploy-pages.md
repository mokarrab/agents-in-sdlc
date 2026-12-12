---
title: "Lección 12 - Publicar el sitio con GitHub Pages"
description: "Utiliza la aplicación GitHub Copilot para configurar un flujo de trabajo de Pages, revisar su solicitud de incorporación de cambios y comprobar el Space Quiz publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Dale al Space Quiz una presencia pública mediante GitHub Pages. Copilot puede preparar el flujo de trabajo y orientar la publicación, pero tú eres responsable de revisar los cambios y confirmar que el sitio esté activo.

En esta lección:

- pedirás a Copilot que configure una publicación en GitHub Pages.
- revisarás el flujo de trabajo y la solicitud de incorporación de cambios antes de combinarla.
- seguirás la publicación y comprobarás el sitio publicado.

## Escenario

El Space Quiz ya está en un repositorio de GitHub, pero las personas necesitan una manera sencilla de probarlo. Publicar el sitio de un único archivo con GitHub Pages lo hace accesible desde una URL pública sin añadir un servidor ni una dependencia de tiempo de ejecución.

## Pedir a Copilot que prepare la publicación

> [!WARNING]
> Crear una solicitud de incorporación de cambios puede confirmar y enviar cambios al repositorio. Revisa la configuración de aprobaciones y el repositorio de destino antes de enviar esta indicación. Con **Approve all**, no esperes otro aviso de confirmación.

En la sesión de la aplicación Copilot de `space-quiz`, envía esta indicación:

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Revisar el flujo de trabajo y la solicitud de incorporación de cambios

1. Confirma que el README se añade solo si el repositorio aún no tiene uno.
2. Revisa los cambios de la solicitud de incorporación de cambios, incluidos los pasos de compilación y publicación del flujo de trabajo, los desencadenadores y los permisos.
3. Confirma que el flujo de trabajo publica desde la rama predeterminada, no desde una solicitud de incorporación de cambios sin combinar.
4. Solicita las correcciones necesarias y revisa el diff actualizado. Espera a que superen las comprobaciones requeridas de la solicitud de incorporación de cambios antes de autorizar la combinación.

## Autorizar la combinación y la publicación

> [!WARNING]
> La siguiente indicación autoriza al agente a combinar la solicitud de incorporación de cambios revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíala solo después de completar la revisión y confirmar el repositorio y la solicitud de incorporación de cambios. La configuración de aprobaciones puede permitir estas acciones sin otro aviso de confirmación.

Reemplaza `<PR_NUMBER>` por el número de la solicitud de incorporación de cambios que revisaste y, después, envía esta indicación independiente:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Diagrama de tres etapas: una solicitud de incorporación de cambios de space-quiz combinada; una ejecución de GitHub Actions Deploy website con los pasos Build website, Upload artifact y Deploy to Pages completada con éxito; y el Space Quiz publicado en yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Comprobar la publicación

1. Sigue la ejecución de publicación de GitHub Actions hasta que finalice correctamente.
2. Abre la URL indicada y confirma que el Space Quiz se carga.

Si el agente no puede activar Pages ni combinar la solicitud de incorporación de cambios, sigue las instrucciones específicas que te proporcione. No consideres completa la tarea hasta que la publicación tenga éxito y el sitio publicado se cargue.

## Resumen y pasos siguientes

Tu Space Quiz ya está disponible como sitio publicado y has comprobado la publicación en lugar de confiar en el informe del agente. Continúa con [Lección 13: Revisión y próximos pasos][next-lesson].

[next-lesson]: ../13-review/
