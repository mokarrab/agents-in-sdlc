---
title: "Lección 6 - Validar la función con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y utilízalo para explorar la función de filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como ya hemos señalado, escribir código implica mucho más que escribir código. Necesitamos trabajar con datos y servicios externos y permitir que Copilot disponga de automatizaciones adicionales. Aquí es donde entran en juego los servidores MCP. Permiten a Copilot superar lo incluido de forma predeterminada en la CLI y proporcionarle más herramientas y servicios.

En esta lección:

- comprenderás qué es Model Context Protocol (MCP) y cómo lo utiliza Copilot CLI.
- añadirás el servidor MCP de Playwright.
- pedirás al agente que controle un navegador y explore la función de filtrado.

## Escenario

Aunque las pruebas unitarias y de extremo a extremo son importantes, validar las actualizaciones de la interfaz requiere interactuar realmente con ella. Quieres que Copilot utilice el sitio en el que trabajas como lo haría una persona usuaria para automatizar mejor los cambios y aumentar la confianza en que las actualizaciones funcionan como se espera.

## ¿Qué es Model Context Protocol (MCP)?

[Model Context Protocol (MCP)][mcp-blog-post] proporciona a los agentes de IA una manera de comunicarse con herramientas y servicios externos. Mediante MCP, los agentes pueden comunicarse con esas herramientas y servicios en tiempo real. Así pueden acceder a información actualizada y realizar acciones en tu nombre.

Estas herramientas y recursos se acceden a través de un servidor MCP, que actúa como puente entre el agente de IA y los servicios externos. Cada servidor MCP representa un conjunto diferente de herramientas y recursos a los que puede acceder el agente.

Dos servidores MCP populares son:

- **[GitHub MCP Server][github-mcp]**: proporciona acceso a API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios de GitHub.
- **[Playwright MCP Server][playwright-mcp-server]**: proporciona capacidades de automatización del navegador mediante Playwright.

Hay muchos otros servidores MCP disponibles. GitHub aloja un [registro de MCP][mcp-registry] para mejorar su descubrimiento y las contribuciones al ecosistema.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia del proyecto. Antes de utilizar uno, revisa su código fuente, verifica el publicador y considera las implicaciones de seguridad.

## Añadir el servidor MCP de Playwright

Si el servidor MCP de Playwright aún no está disponible, añádelo para que Copilot pueda interactuar con el sitio como lo haría una persona usuaria.

> [!NOTE]
> Si Playwright MCP ya está configurado en Copilot CLI, omite estos pasos de configuración y continúa con la siguiente sección.

1. Vuelve a tu codespace.
2. Abre el diálogo para añadir un servidor MCP mediante el siguiente comando en Copilot CLI:

   ```plaintext
   /mcp add
   ```

3. En el campo de nombre, introduce `playwright` y pulsa <kbd>Tab</kbd>.
4. Confirma el tipo de servidor **STDIO** pulsando <kbd>Enter</kbd> y luego <kbd>Tab</kbd>.
5. Pega lo siguiente en el diálogo **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pulsa <kbd>Control</kbd>+<kbd>S</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para guardar el nuevo servidor MCP.
7. Pulsa <kbd>Esc</kbd> para salir del diálogo MCP.

## Pedir a Copilot que explore la función mediante Playwright

Anteriormente confirmaste manualmente que la función se comporta como se espera. Ahora utilicemos el servidor MCP de Playwright disponible en Copilot para hacer lo mismo.

1. Utiliza la siguiente indicación para pedir a Copilot que utilice Playwright MCP y valide la función:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> No necesitas indicar explícitamente a Copilot que utilice el servidor MCP, ya que normalmente podrá averiguarlo por sí mismo. Pero, como sabes qué herramienta debería utilizar, no está de más orientarlo. Así se obtienen resultados más coherentes y se ahorran algunos tokens.

2. Observa cómo Copilot enumera los pasos que realiza en el navegador para confirmar el funcionamiento.
3. Lee el informe y asegúrate de que todo se comporta como se espera.

Copilot iniciará el servidor, utilizará Playwright para interactuar con el sitio, detendrá el servidor y proporcionará un informe.

## Resumen y pasos siguientes

¡Enhorabuena! Has utilizado el servidor MCP de Playwright para explorar la función en un navegador real desde Copilot CLI. Resumiendo:

- has aprendido qué es Model Context Protocol (MCP) y cómo lo utiliza Copilot CLI.
- has añadido el servidor MCP de Playwright si no estaba disponible.
- has pedido al agente que controle un navegador y explore la función de filtrado.

A continuación, [crea un agente personalizado de QA][next-lesson] que reúna la habilidad y las herramientas del navegador en una función especializada.

## Recursos

- [Qué es MCP y por qué está en boca de todos][mcp-blog-post]
- [Servidor Microsoft Playwright MCP][playwright-mcp-server]
- [Añadir servidores MCP a Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
