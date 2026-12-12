---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es fundamental al trabajar con IA generativa. Si una tarea debe realizarse de una manera concreta o hay información de referencia que Copilot debería conocer, debes asegurarte de que ese contexto sea accesible. Hay varias formas de compartir contexto específico con Copilot; una de las principales son los [archivos de instrucciones][instruction-files], mediante los cuales proporciona orientación para la generación de código.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto específico del proyecto, las directrices de programación y los estándares de documentación mediante instrucciones personalizadas del repositorio y archivos con ámbito por ruta.
- generarás el primer conjunto de datos para el filtrado —un ayudante de editoriales— con las instrucciones actuales.
- añadirás un nuevo estándar aplicable a todo el repositorio en `.github/copilot-instructions.md`.
- volverás a ejecutar la misma indicación y comprobarás que el código generado adopta el nuevo estándar.
- confirmarás la actualización de instrucciones y el conjunto de filtrado en `main` para que Copilot pueda utilizar la orientación actualizada en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede apartarse de algunos estándares definidos. Copilot no es determinista. El objetivo es observar la tendencia del cambio de comportamiento después de actualizar las instrucciones, no obtener una coincidencia carácter por carácter.

## Archivos de instrucciones

### Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices y requisitos para sus prácticas de desarrollo. Estos incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe utilizar el modo oscuro y tener una apariencia moderna.
- La documentación debe añadirse al código mediante comentarios TSDoc.
- Debe añadirse un bloque de comentarios al principio de cada archivo que describa su función.

Mediante los archivos de instrucciones te asegurarás de que Copilot tenga la información adecuada para realizar las tareas conforme a estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar a Copilot contexto y preferencias para que comprenda mejor tu estilo de programación y tus requisitos. Esta función puede ayudarte a orientar las sugerencias y los fragmentos de código. Puedes especificar convenciones de programación, bibliotecas preferidas y tipos de comentarios. Puedes crear instrucciones para todo el repositorio o para tipos de archivo concretos.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en todas las solicitudes realizadas para el repositorio. Debe contener información del proyecto: contexto relevante para la mayoría de las solicitudes de chat o CLI.
- Los archivos `.github/instructions/*.instructions.md`, que pueden crearse para tareas o tipos de archivo concretos. Permiten proporcionar directrices para lenguajes como TypeScript o Astro, o tareas como crear un componente de interfaz o pruebas unitarias.

> [!NOTE]
> Cuando trabajas en el IDE, los archivos de instrucciones solo se utilizan para generar código en Copilot Chat, no para completar código ni para sugerir modificaciones siguientes.
>
> Copilot Chat, Copilot CLI y el agente en la nube utilizan los archivos del repositorio y los archivos `*.instructions.md` con frontmatter `applyTo` al generar código.
>
> Por último, Copilot [admite archivos de instrucciones que siguen otros estándares][custom-instructions-support], incluidos AGENTS.md y CLAUDE.md.

### Procedimientos recomendados para gestionar archivos de instrucciones

Una explicación completa sobre cómo crear archivos de instrucciones queda fuera del alcance de este taller. Los ejemplos del proyecto muestran un enfoque representativo:

- Mantén las instrucciones de `copilot-instructions.md` centradas en el proyecto: descripción de lo construido, estructura del proyecto y estándares globales.
- Utiliza `*.instructions.md` para proporcionar instrucciones específicas según el tipo de archivo —pruebas unitarias, componentes de Astro, capa de datos— o la tarea.
- Utiliza lenguaje natural, indicaciones claras y ejemplos de cómo debería o no debería ser el código.

No existe una única forma correcta de crear instrucciones, igual que no existe una única forma de utilizar la IA. Mediante la experimentación descubrirás qué funciona mejor en tu proyecto.

> [!TIP]
> Todo proyecto que utilice GitHub Copilot debería tener una colección sólida de archivos de instrucciones. Al explorarlos, encontrarás archivos para numerosas tareas, incluidas [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions].
>
> Copilot también puede generar archivos de instrucciones. Cada entorno lo expone de forma distinta, por ejemplo mediante **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI.
>
> ¿Buscas plantillas o un punto de partida? Explora [awesome-copilot][awesome-copilot], un repositorio con archivos de instrucciones, agentes personalizados y otros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar los archivos de instrucciones personalizadas del proyecto

Dedica un momento a leer los archivos que incluye el repositorio: hay un `copilot-instructions.md` principal y una colección de archivos `*.instructions.md` para diferentes tareas. Ábrelos en el editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y observa la breve descripción del proyecto y secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, observa la guía anidada de **GitHub Actions Workflows**.
3. Abre `.github/instructions` y explora su contenido. Encontrarás instrucciones para archivos de Astro, la capa de datos de Drizzle, pruebas y otros elementos.
4. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo` al principio: determina, mediante un patrón de glob relativo a la raíz del repositorio, qué archivos reciben las instrucciones.
5. Revisa las instrucciones específicas para crear pruebas unitarias.
6. Finalmente, abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Observa los enlaces a otros archivos de instrucciones y a archivos existentes del proyecto. Esto permite dividir conjuntos grandes en archivos reutilizables y señalar ejemplos que Copilot puede seguir.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de código, pero todavía no exige documentación dentro del código. En los siguientes pasos añadirás reglas para comentarios TSDoc y encabezados de archivo.

## Crear una rama para los cambios

Sigamos algunos procedimientos recomendados y creemos una rama para los cambios.

1. Vuelve a tu codespace desde el ejercicio anterior.
2. Abre un terminal nuevo pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y cambia a una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Utilizar Copilot Chat **antes** de actualizar las instrucciones

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de comenzar los ejercicios, vuelve al codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. El modo y el modelo pueden variar; cada paso lo indicará.

Para ver el efecto de las instrucciones personalizadas, comienza enviando una indicación con el archivo actual en vigor. Después, lo actualizarás y volverás a enviar la misma indicación para ver la diferencia.

1. Cierra las pestañas abiertas de ejercicios anteriores para que Copilot tome solo el contexto que necesitas.
2. Abre `src/lib/publishers.ts` para que Copilot sepa dónde debe quedar el ayudante.
3. Selecciona **Agent** en el selector de agentes de la vista de chat.

   ![Captura del selector de modo del agente en la vista de chat](../../../_images/shared-chat-mode-selector.png)

4. Envía la siguiente indicación:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explorará el proyecto y aplicará cambios, normalmente en el archivo de ayuda y sus pruebas.
6. Observa que el ayudante propuesto es una función tipada que recibe un cliente `db` como primer argumento y devuelve una matriz tipada de editoriales. Esto procede de las convenciones de la capa de datos de `.github/instructions/drizzle.instructions.md`.
7. Observa que el código propuesto no incluye comentarios TSDoc ni un encabezado de archivo.

> [!CAUTION]
> Como Copilot no es determinista, existe la posibilidad de que añada comentarios TSDoc sin que se lo indiques. Si ocurre, no hay problema: el objetivo sigue siendo observar la mejora de coherencia después de actualizar las instrucciones.

## Añadir un nuevo estándar al repositorio

Como hemos señalado, `.github/copilot-instructions.md` proporciona información global del proyecto a Copilot. Vamos a documentar los estándares de programación para mejorar las sugerencias de código.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, cerca de la línea 27. Observa que ya documenta los estándares, pero no requiere documentación dentro del código.
3. Añade las siguientes líneas justo debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Las instrucciones pueden existir en el ámbito del repositorio (`.github/copilot-instructions.md`) para indicaciones globales, o como archivos `*.instructions.md` para lenguajes y tareas concretas. El archivo global es el lugar adecuado para estándares aplicables a todo el proyecto.

## Volver a ejecutar la indicación y observar el cambio

1. Vuelve a Copilot Chat y selecciona **New Chat** para limpiar el contexto.
2. Abre de nuevo `src/lib/publishers.ts` para centrar a Copilot en el archivo correcto.
3. Envía la **misma indicación** que antes:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observa que el archivo propuesto comienza ahora con un bloque de comentarios similar a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Observa que la función propuesta incluye ahora un comentario TSDoc similar a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Acabas de orientar a Copilot para que siga un nuevo estándar del proyecto y lo aplique a código real que se utilizará en el siguiente ejercicio.

## Confirmar las instrucciones y enviar la rama

Los archivos de instrucciones se gestionan como el resto de los activos del repositorio.

1. Abre una ventana de terminal nueva pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Confirma que están presentes la actualización de instrucciones y los cambios del ayudante ejecutando:

   ```bash
   git status
   ```

3. Prepara y confirma la actualización y todos los archivos modificados por Copilot:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Si git status muestra más actualizaciones, por ejemplo pruebas, añade esos archivos.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envía la rama:

   ```bash
   git push -u origin custom-instructions
   ```

## Crear y combinar una solicitud de incorporación de cambios

Con la rama enviada, crea una solicitud de incorporación de cambios relacionada con la incidencia de la lista de pendientes que trata de las instrucciones. Copilot puede encontrar la incidencia y crear la PR mediante las herramientas de GitHub ya conectadas.

> [!NOTE]
> Esta es la primera actividad en la que Copilot actúa en GitHub. La plantilla ya conecta las herramientas de GitHub al espacio de trabajo. La primera vez que Copilot utilice una, VS Code puede pedirte autenticarte.

1. Abre Copilot Chat dentro del codespace.
2. Pulsa <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir Copilot Chat y confirma que **Agent** está seleccionado.
3. Pide a Copilot que encuentre la incidencia relacionada con las instrucciones y cree una PR que describa tanto la actualización como el nuevo ayudante:

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot buscará la incidencia y creará la PR.
5. Cuando se solicite **Allow**, revisa la acción y selecciona **Allow** si procede.
6. Cuando la PR esté creada, pide a Copilot que la combine y vuelva a `main`:

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Cuando se solicite autorización para ejecutar acciones de GitHub y comandos de shell, revisa la acción y selecciona **Allow** si procede.

¡Ya has creado y combinado una solicitud de incorporación de cambios con ayuda de GitHub Copilot!

## Resumen y pasos siguientes

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones y has utilizado Copilot Chat en VS Code para:

- enviar una indicación de generación de código y observar el resultado con las instrucciones existentes.
- añadir un nuevo estándar global a `.github/copilot-instructions.md`.
- volver a ejecutar la misma indicación y observar cómo el código adopta el nuevo estándar.
- confirmar la actualización y el ayudante en `main` para que el siguiente ejercicio pueda aprovecharlos.

A continuación, pondrás estas instrucciones en práctica en el [modo agente][next-lesson] mientras Copilot añade una función nueva al código.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Procedimientos recomendados para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Instrucciones personalizadas para GitHub Copilot][personal-instructions]
- [Awesome Copilot — una colección de archivos de instrucciones][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
