---
title: "Exercício 2 - Adicionar uma funcionalidade nova no modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Mesmo uma pequena alteração em um aplicativo pode exigir modificações em vários arquivos e a execução de testes. As pessoas desenvolvedoras precisam localizar os arquivos relacionados, fazer alterações, executar testes, corrigir erros, encontrar arquivos omitidos e repetir o processo.

É nesse cenário que o modo de agente do Copilot pode ajudar.

O modo de agente do Copilot foi projetado para trabalhar de forma mais autônoma no IDE. Ele explora a estrutura do projeto como uma pessoa desenvolvedora faria, aplica as alterações necessárias, executa testes e corrige problemas encontrados. Neste exercício, você verá como usar o modo de agente para adicionar uma funcionalidade ao site.

> [!NOTE]
> Apesar dos nomes semelhantes, o modo de agente e o agente de nuvem funcionam de maneiras diferentes. O modo de agente trabalha no IDE e oferece feedback rápido e iterativo. O agente de nuvem interage por issues e pull requests e trabalha de forma assíncrona, como uma pessoa integrante da equipe.

Neste exercício, você vai:

- entender como o modo de agente do Copilot explora o projeto, encontra arquivos relacionados e coordena alterações.
- implementar uma funcionalidade na interface e na camada de dados com o modo de agente do GitHub Copilot.
- revisar alterações e testes gerados pelo modo de agente antes de mesclá-los na base de código.

## Cenário

À medida que o catálogo de jogos cresce, as pessoas usuárias precisam filtrar os jogos por categoria e editora. No exercício anterior, você criou um auxiliar de publishers. Agora usará o modo de agente para concluir o restante da camada de dados, da interface e dos testes.

## Executar o site da Tailspin Toys

Antes de aplicar alterações, examine o site da Tailspin Toys e confirme o estado atual das funcionalidades.

Este site é uma plataforma de financiamento coletivo para jogos de tabuleiro com temática de desenvolvedores. As pessoas usuárias podem consultar uma lista de jogos e suas páginas de detalhes. O projeto é um único aplicativo Astro que renderiza HTML estático em tempo de compilação. As páginas consultam diretamente o banco SQLite local por meio do Drizzle ORM em seu frontmatter. Não há uma API backend separada nem framework de interface no cliente. Os auxiliares reutilizáveis ficam em `src/lib/`, e as interações são implementadas em pequenos blocos `<script>` do Astro que usam APIs DOM padrão.

### Iniciar o site

Use `npm run dev` para iniciar o servidor de desenvolvimento Astro único. Siga estas etapas no GitHub Codespace.

1. Volte ao Codespace. No exercício anterior, você já deve estar em `main`.
2. Pressione <kbd>Control</kbd>+<kbd>\`</kbd> no Mac ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> no Windows/Linux para abrir um novo terminal.
3. Crie e selecione uma branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

   Quando o servidor Astro estiver pronto, a saída mostrará uma URL semelhante a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se aparecer uma caixa de diálogo solicitando que você abra `http://localhost:4321` em uma janela do navegador, selecione **x** para fechá-la.

5. Mantenha pressionada a tecla <kbd>Command</kbd> no Mac ou <kbd>Ctrl</kbd> no Windows/Linux e selecione o endereço do servidor, `http://localhost:4321`.

> [!NOTE]
> Quando você seleciona o URL localhost no terminal de um Codespace, ele é convertido em `https://<your-codespace-name>-4321.app.github.dev/`. Esse endereço se conecta ao túnel privado do Codespace em que o servidor está sendo executado.

### Explorar o site

Com o site em execução, examine suas principais funcionalidades:

- **Página inicial**: mostra a lista de jogos de tabuleiro, com título, imagem e descrição.
- **Página de detalhes**: ao selecionar um jogo, exibe título, descrição, editora, categoria e outras informações.

## Examinar o backlog no Copilot

> [!TIP]
> Antes de iniciar os próximos exercícios, volte ao Codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa nova.

A implementação inicial já está funcionando, mas o site precisa de novas funcionalidades. Primeiro, examine o backlog. Ao criar o projeto a partir do modelo, o backlog de issues do GitHub também foi criado. Peça ao GitHub Copilot que liste as issues.

1. Na visualização do Chat, selecione **Agent** no seletor de agente. O modo de agente pode planejar alterações em vários arquivos e executar comandos e ferramentas no terminal.

   ![Captura do seletor de modo na visualização do Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos disponíveis.

> [!CAUTION]
> Isso não significa que o modelo seja preferido pelos autores do workshop. Ele foi usado durante a criação deste workshop e, por isso, aparece nas instruções. Modelos de linguagem grandes são probabilísticos, então suas sugestões podem diferir da descrição. Isso é normal.

> [!NOTE]
> Devido à natureza probabilística, o Copilot pode usar outros comandos MCP, mas ainda deverá concluir a tarefa.

3. Envie o seguinte prompt para pedir ao Copilot que mostre o backlog:

   ```plaintext
   Mostre os itens do backlog no meu repositório do GitHub. Ajude-me a priorizá-los pelo valor que oferecem às pessoas usuárias.
   ```

4. Selecione **Continue** para executar o comando que lista todas as issues.
5. Revise a lista de issues gerada.

Você verá que o Copilot pode até priorizar o trabalho com base no que considera mais útil às pessoas usuárias.

## Revisar os arquivos de instruções

Antes de pedir ao Copilot que gere código, revise os arquivos de instruções que fornecem o contexto necessário. A funcionalidade da interface é guiada pelo [arquivo de instruções de UI](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md).

1. No Codespace, vá a `.github/instructions/ui.instructions.md`.
2. Confirme as orientações gerais para adicionar funcionalidades:
   - visão geral da arquitetura;
   - projeto de componentes, testabilidade e princípios de acessibilidade;
   - links para instruções por tipo de arquivo, como Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Os arquivos de instruções podem referenciar outros arquivos de instruções e arquivos do projeto. Os caminhos são resolvidos a partir da localização do arquivo de instruções. Isso permite reutilizar orientação, dividir instruções e fornecer exemplos e modelos.

## Implementar a funcionalidade de filtragem

Para concluir a filtragem, é necessário alterar pelo menos três partes do aplicativo:

- adicionar ou aprimorar a lógica de filtragem na camada de dados (`src/lib/`);
- adicionar ou atualizar testes da filtragem;
- adicionar os controles de filtragem à página de listagem de jogos.

Também é necessário executar os testes antes de mesclar o trabalho na base de código. O modo de agente do Copilot pode realizar essas tarefas.

1. Continue a conversa atual ou selecione **New Chat**.
2. Selecione **Add Context**, depois **Instructions** e, por fim, **ui** para adicionar o arquivo de instruções.

   ![Exemplo de seleção do arquivo de instruções de UI](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** está selecionado no seletor de modo da visualização do Chat.
4. Confirme que **Claude Sonnet 4.5** está selecionado como modelo.
5. Peça ao Copilot que implemente a funcionalidade com base na issue relacionada no backlog:

   ```plaintext
   Com base nos requisitos da issue relacionada no backlog do GitHub, adicione filtros por editora e categoria ao site. Você já criou o auxiliar de publishers no exercício anterior, então preserve esse trabalho e aprimore-o conforme necessário. Complete a camada de dados, a interface e os testes. Confirme que todos os testes passam. Como o servidor já está em execução, não reinicie-o.
   ```

6. Observe o Copilot explorar o projeto e localizar os arquivos relacionados à funcionalidade. Ele encontrará e alterará os auxiliares de dados, a interface e os testes e executará os testes.

   ![Captura do Copilot explorando arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> O Copilot pode levar alguns minutos para explorar o projeto, editar arquivos e executar testes. Durante o trabalho, o editor pode mostrar controles **Keep** e **Undo**. Quando o Copilot terminar, todos os arquivos terão esses controles; não é necessário selecionar enquanto o trabalho está em andamento.

7. Quando solicitado, selecione **Continue** para permitir a execução dos testes.

   ![Caixa de diálogo para confirmar a execução dos testes no Copilot Chat](../../../_images/ex3-agent-mode-run-tests.png)

8. O Copilot pode pausar ou encontrar falhas. Ele repetirá a geração e a execução de testes até que não haja mais erros.

   ![Captura mostrando uma sessão completa no modo de agente](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Examine o código gerado para confirmar se não há problemas.

> [!CAUTION]
> Todo código gerado pelo Copilot ou por outra ferramenta de IA deve ser revisado.

10. Volte ao navegador com o site em execução e examine a nova funcionalidade.
11. Se a funcionalidade estiver correta e o código tiver sido revisado, selecione **Keep** na janela do Copilot Chat.

## Resumo e próximos passos

Você viu como usar o modo de agente do GitHub Copilot para adicionar uma funcionalidade ao site da Tailspin Toys. Neste exercício, você:

- implementou uma funcionalidade na interface e na camada de dados.
- observou o modo de agente explorar o projeto e coordenar alterações nos arquivos relacionados.
- revisou alterações e testes antes de mesclar o trabalho na base de código.

Em seguida, [teste a funcionalidade com o servidor Playwright MCP][next-lesson] e abra uma pull request.

## Recursos

- [Modos Ask, Edit e Agent do Copilot: diferenças e usos][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
