---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente en la nube de Copilot →][next-lesson]

El contexto es fundamental cuando se trabaja con IA generativa. Si una tarea debe realizarse de una manera concreta o hay información de referencia que Copilot debería conocer, debes asegurarte de que ese contexto esté accesible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esas indicaciones para que Copilot entienda no solo **qué** quieres que haga, sino **cómo** quieres que lo haga.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto específico del proyecto, las directrices de programación y los estándares de documentación mediante instrucciones personalizadas del repositorio y archivos de instrucciones con ámbito por ruta.
- añadirás un nuevo estándar aplicable a todo el repositorio en `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los entornos de VS Code y CLI, aquí no ejecutarás una indicación de antes/después: el agente en la nube de Copilot trabaja de forma asincrónica en incidencias de GitHub, por lo que el impacto es más difícil de demostrar lado a lado en tiempo real. Verás la influencia del archivo de instrucciones más adelante, al revisar las solicitudes de incorporación de cambios creadas por el agente en la nube.

## Archivos de instrucciones

### Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices y requisitos para sus prácticas de desarrollo. Estos incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz de usuario debe utilizar el modo oscuro y tener una apariencia moderna.
- La documentación debe añadirse al código mediante comentarios de documentación TSDoc.
- Debe añadirse un bloque de comentarios al principio de cada archivo que describa su función.

Mediante los archivos de instrucciones te asegurarás de que Copilot tenga la información adecuada para realizar las tareas conforme a estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar a Copilot contexto y preferencias para que comprenda mejor tu estilo de programación y tus requisitos. Esta función puede ayudarte a orientar a Copilot hacia sugerencias y fragmentos de código más relevantes. Puedes especificar tus convenciones de código, bibliotecas preferidas y tipos de comentarios que deseas incluir. Puedes crear instrucciones para todo el repositorio o para tipos de archivos específicos.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones enviado a Copilot en **cada** solicitud realizada para el repositorio. Debe contener información del proyecto —contexto relevante para la mayoría de las solicitudes enviadas a Copilot desde el chat o la CLI—, como la pila tecnológica, una descripción de lo que se está creando, prácticas recomendadas y otras indicaciones globales.
- Los archivos `.github/instructions/*.instructions.md` pueden crearse para tareas o tipos de archivo concretos. Puedes utilizarlos para proporcionar directrices para lenguajes como TypeScript o Astro, o para tareas como crear un componente de interfaz o un conjunto nuevo de pruebas unitarias.

> [!NOTE]
> Al trabajar en el IDE, los archivos de instrucciones solo se utilizan para generar código en Copilot Chat, no para completar código ni para sugerir modificaciones siguientes.
>
> Copilot Chat, Copilot CLI y el agente en la nube de Copilot utilizan los archivos de instrucciones tanto del repositorio como los archivos `*.instructions.md` con frontmatter `applyTo` al generar código.
>
> Por último, Copilot [admite archivos de instrucciones con otros estándares][custom-instructions-support], incluidos AGENTS.md y CLAUDE.md.

### Procedimientos recomendados para gestionar archivos de instrucciones

Una conversación completa sobre cómo crear archivos de instrucciones queda fuera del alcance de este taller. Sin embargo, los ejemplos incluidos en el proyecto proporcionan un enfoque representativo. En términos generales:

- Mantén las instrucciones de `copilot-instructions.md` centradas en la orientación del proyecto, como una descripción de lo que se está creando, la estructura del proyecto y los estándares globales de programación.
- Utiliza archivos `*.instructions.md` para proporcionar instrucciones específicas para tipos de archivo —pruebas unitarias, componentes de Astro, capa de datos— o tareas concretas.
- Utiliza lenguaje natural. Mantén las indicaciones claras y proporciona ejemplos de cómo debería o no debería ser el código.

No existe una única forma correcta de crear archivos de instrucciones, igual que no existe una única forma de utilizar la IA. Mediante la experimentación descubrirás qué funciona mejor en tu proyecto.

> [!TIP]
> Todo proyecto que utilice GitHub Copilot debería tener una colección sólida de archivos de instrucciones. Al explorar los de este proyecto, verás archivos para numerosos tipos de tareas, incluidas [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions].
>
> Copilot también puede ayudar a generar archivos de instrucciones. Cada entorno lo expone de manera distinta —por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI—, y la lección correspondiente lo indicará cuando sea relevante.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar los archivos de instrucciones personalizadas del proyecto

Dedica un momento a leer los archivos de instrucciones que incluye este repositorio: hay un `copilot-instructions.md` principal y una colección de archivos `*.instructions.md` para diversas tareas. Ábrelos en el editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y observa la breve descripción del proyecto y secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, observa la guía anidada de **GitHub Actions Workflows**.
3. Abre la carpeta `.github/instructions` y explora su contenido. Encontrarás instrucciones para archivos de Astro, la capa de datos de Drizzle, pruebas y otros elementos.
4. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo` al principio; determina, mediante un patrón de glob relativo a la raíz del repositorio, qué archivos reciben las instrucciones. Aquí, cualquier archivo de prueba de TypeScript, por ejemplo uno que coincida con `**/*.test.ts`, se incluye.
5. Revisa las instrucciones específicas para crear pruebas unitarias de este proyecto.
6. Finalmente, abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Observa los enlaces a otros archivos de instrucciones y a archivos existentes del proyecto. Esto permite dividir conjuntos grandes de instrucciones en archivos reutilizables y más pequeños y señalar a Copilot ejemplos que seguir al generar código.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de código del proyecto, pero todavía no exige documentación dentro del código. En los siguientes pasos añadirás reglas para comentarios de documentación TSDoc y encabezados de comentarios en los archivos.

## Añadir un nuevo estándar del repositorio

El siguiente paso es la única modificación de edición que realizarás aquí: añade una regla global que indique que la documentación debe vivir en el código mediante comentarios TSDoc y un encabezado de comentario a nivel de archivo. El agente en la nube recogerá esta regla al trabajar en las incidencias que le asignarás más adelante.

Antes de editar, crea una rama:

1. Desde la terminal del codespace, crea y cambia a una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como hemos señalado antes, `.github/copilot-instructions.md` está diseñado para proporcionar información del proyecto a Copilot. Vamos a asegurarnos de que los estándares de programación estén documentados para mejorar las sugerencias de código.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, cerca de la línea 27. Observa que documenta los estándares del proyecto, pero aún no incluye una regla para documentación dentro del código.
3. Añade las siguientes líneas de Markdown justo debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Como viste en la lección anterior, los archivos de instrucciones pueden crearse en el ámbito del repositorio (`.github/copilot-instructions.md`) para indicaciones globales o como archivos `*.instructions.md` para lenguajes, tipos de archivo o tareas concretas. El archivo del repositorio es el lugar adecuado para estándares globales como la regla de comentarios de documentación que acabas de añadir.

## Confirmar, enviar y combinar la actualización de instrucciones

El agente en la nube lee los archivos de instrucciones de la rama a la que apunta la incidencia. Cuando asignes una incidencia a Copilot en el siguiente ejercicio, este partirá de `main`, así que los cambios deben llegar a `main` para que el agente los detecte.

1. Prepara los cambios y confirma:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios desde `custom-instructions-cloud` hacia `main` en github.com y combínala. El agente en la nube leerá estas instrucciones al trabajar en las incidencias asignadas en el siguiente ejercicio.

> [!TIP]
> Si prefieres trabajar directamente en `main` para este taller, puedes omitir la rama y confirmar directamente en `main`.

## Resumen y pasos siguientes

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones de este proyecto y has añadido un nuevo estándar global a `.github/copilot-instructions.md`. Verás aplicado ese estándar en las solicitudes de incorporación de cambios que genere el agente en la nube.

Después, [asignarás tu primera incidencia al agente en la nube de Copilot][next-lesson].

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
