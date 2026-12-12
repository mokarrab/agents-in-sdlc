---
title: "Exercício 3 - Testar funcionalidades com o servidor Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo de agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você criou a funcionalidade de filtragem no modo de agente. Antes de abrir uma pull request, confirme que ela funciona no navegador. Em vez de operar o aplicativo manualmente, conecte o **servidor Playwright MCP** e peça ao Copilot que teste a funcionalidade em um navegador real. Depois, publique a branch e abra a PR.

Neste exercício, você vai:

- aprender o que é o Model Context Protocol (MCP) e como servidores MCP adicionam ferramentas ao Copilot.
- adicionar o servidor Playwright MCP ao workspace.
- pedir ao Copilot que teste manualmente a filtragem no navegador.
- publicar a branch e abrir a pull request da filtragem.

## O que é o Model Context Protocol (MCP)?

O modo de agente fica ainda mais poderoso quando pode usar ferramentas externas ao editor. O Model Context Protocol (MCP) é um padrão que permite ao Copilot comunicar-se com ferramentas e serviços externos.

![Diagrama mostrando como o modo de agente interage com contexto, LLM, servidores MCP e ferramentas fornecidas por extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

O [Model Context Protocol (MCP)][mcp-blog-post] permite que agentes de IA comuniquem-se com ferramentas e serviços externos. Com o MCP, agentes podem consultar recursos atualizados e usar ferramentas para executar ações em seu nome.

Os agentes acessam ferramentas e recursos por meio de servidores MCP. O servidor funciona como uma ponte entre o agente e recursos externos, como APIs existentes ou pacotes locais. Cada servidor MCP fornece ao agente um conjunto de ferramentas e recursos.

Entre os servidores MCP populares estão:

- **[Servidor GitHub MCP][github-mcp-server]**: fornece acesso a APIs para gerenciar repositórios, issues e pull requests do GitHub.
- **[Servidor Playwright MCP][playwright-mcp-server]**: fornece automação de navegador usando o Playwright.

Há muitos servidores MCP disponíveis. O GitHub mantém um [registro MCP][mcp-registry] para melhorar a descoberta e as contribuições ao ecossistema.

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência do projeto. Antes de usar um, revise o código-fonte, confirme o editor e considere as implicações de segurança. Use apenas servidores confiáveis e tenha cuidado ao conceder acesso a recursos ou ações sensíveis.

## Revisar a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste workspace do VS Code.

1. No Codespace, abra `.vscode/mcp.json`.
2. Confirme que o servidor `github` já está configurado:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

O servidor `github` já está incluído no modelo do projeto, permitindo que o Copilot leia o backlog nas etapas anteriores. Ele usa o [servidor remoto do GitHub MCP][remote-github-mcp-server], portanto não precisa ser instalado localmente. O VS Code se conecta por HTTP e solicita autenticação ao GitHub na primeira vez que o Copilot usa as ferramentas.

## Adicionar o servidor Playwright MCP

Agora, adicione um segundo servidor. O [servidor Playwright MCP][playwright-mcp-server] fornece ao Copilot um navegador para testar a funcionalidade.

1. Em `.vscode/mcp.json`, adicione a entrada `playwright` ao lado de `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Salve o arquivo.

Ao contrário do servidor remoto `github`, o servidor `playwright` é local: o VS Code o inicia executando `npx @playwright/mcp@latest`. O argumento `--headless` faz o Playwright executar o navegador sem mostrar uma janela. Como o Codespace não oferece uma área de trabalho gráfica, essa configuração é necessária.

> [!NOTE]
> O projeto Tailspin Toys já usa o Playwright em testes ponta a ponta, portanto os navegadores necessários provavelmente já estão instalados. Se o Copilot informar que o navegador não está disponível, peça que execute `npx playwright install chromium` e tente novamente.

## Iniciar e autorizar o servidor

O VS Code inicia os servidores MCP sob demanda, quando o Copilot usa suas ferramentas pela primeira vez, e pode pedir que você confirme se confia no servidor.

1. Em `.vscode/mcp.json`, selecione a ação **Start** acima da entrada `playwright` para iniciar o servidor e confirmar a configuração.
2. Se o VS Code perguntar se você confia no servidor, revise a configuração e selecione a opção de confiança.

Você pode ignorar a inicialização manual. Nesse caso, o VS Code iniciará o servidor e solicitará autorização na próxima vez que o Copilot usar suas ferramentas pela primeira vez.

## Testar a funcionalidade de filtragem

O [servidor Playwright MCP][playwright-mcp-server] fornece um navegador real que o Copilot pode controlar. O agente pode abrir e navegar pelas páginas, aplicar filtros, ler os resultados e produzir um resumo. Isso permite uma confirmação rápida da funcionalidade sem sair da conversa.

O servidor usa a [árvore de acessibilidade][playwright-mcp-server] da página em vez de capturas de tela. Dessa forma, o agente examina elementos estruturados e rotulados, como botões, links e itens de lista, de maneira semelhante às tecnologias assistivas. Ao confirmar rapidamente a funcionalidade, você também realiza uma pequena verificação de acessibilidade.

Com o servidor conectado e o aplicativo em execução, peça ao Copilot que teste a funcionalidade:

```text
Use o servidor Playwright MCP para abrir um navegador no aplicativo em execução (http://localhost:4321) e verificar a nova funcionalidade de filtragem de jogos.

1. Vá à página de jogos e registre quantos jogos estão exibidos.
2. Aplique o filtro de categoria e confirme que somente jogos dessa categoria são exibidos.
3. Limpe o filtro de categoria e aplique o filtro de editora. Confirme que somente jogos dessa editora são exibidos.
4. Aplique os filtros de categoria e editora juntos e confirme que os resultados atendem aos dois critérios.

Informe o que você confirmou em cada etapa e indique qualquer item que não tenha funcionado como esperado.
```

O Copilot iniciará o navegador por meio do servidor Playwright MCP, executará cada etapa e informará o resultado. Compare o relatório com os critérios de aceitação da issue. Se houver problemas, peça uma correção antes de abrir a pull request.

> [!NOTE]
> Para executar este teste, o aplicativo deve estar disponível em `http://localhost:4321`. Se você tiver interrompido o servidor de desenvolvimento, reinicie-o antes de enviar o prompt. Na primeira vez que o Copilot usar o servidor Playwright MCP, talvez seja necessário baixar o navegador. Se ele informar que o navegador não está disponível, peça para executar `npx playwright install chromium` e tentar novamente.

## Publicar a branch e criar uma pull request

Depois de confirmar que a funcionalidade funciona, abra uma pull request (PR) para revisão pela equipe. Primeiro, publique a branch `filtering-vscode`.

1. Na visualização **Source Control** do Codespace, revise as alterações feitas pelo Copilot.
2. Selecione o ícone **+** para preparar as alterações.
3. Use o botão **Sparkle** para gerar uma mensagem de commit.

   ![Painel Source Control mostrando alterações feitas pelo Copilot](../../../_images/ex3-source-control-changes.png)

4. Selecione **Publish** para enviar a branch ao repositório.

## Criar a pull request

Há várias maneiras de criar uma PR, inclusive pelo github.com ou pela GitHub CLI. Peça ao Copilot que encontre a issue relacionada e crie uma PR vinculada a partir da branch atual.

1. Na visualização do Copilot Chat, selecione **New Chat** para iniciar uma nova sessão.
2. Confirme que **Agent** está selecionado no seletor de agente para permitir que o Copilot use as ferramentas do GitHub.
3. Peça ao Copilot que crie a PR:

   ```plaintext
   Encontre no repositório a issue sobre filtragem por categoria e editora. Crie uma nova pull request a partir da branch atual e vincule-a à issue correta.
   ```

4. Quando solicitado, selecione **Continue** para permitir que o Copilot use as ferramentas. Na primeira utilização das ferramentas do GitHub, pode ser necessário autenticar sua conta.
5. Observe o Copilot procurar a issue correta e criar a PR.
6. Selecione o link gerado pelo Copilot e revise a pull request, mas **não a mescle ainda**.

## Resumo e próximos passos

Neste exercício, você:

- aprendeu o que é o Model Context Protocol (MCP) e como servidores MCP adicionam ferramentas ao Copilot.
- adicionou o servidor Playwright MCP ao workspace.
- usou o Playwright MCP para testar diretamente a filtragem no navegador.
- publicou a branch e abriu uma pull request da funcionalidade.

Você usou um servidor MCP para *testar* a funcionalidade. Porém, há muitas formas de ampliar o Copilot. Em seguida, [crie um agente personalizado][next-lesson] para simplificar tarefas como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todos estão falando sobre isso?][mcp-blog-post]
- [Servidor Microsoft Playwright MCP][playwright-mcp-server]
- [Servidor GitHub MCP][github-mcp-server]
- [Registro MCP do GitHub][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
