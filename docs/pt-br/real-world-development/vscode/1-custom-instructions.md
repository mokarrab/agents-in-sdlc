---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo de agente →][next-lesson]

Contexto é essencial ao usar IA generativa. Quando uma tarefa deve ser realizada de uma maneira específica ou há informações de contexto que o Copilot precisa conhecer, esse contexto deve estar disponível ao Copilot. Uma das formas de compartilhar contexto é por meio de [arquivos de instruções][instruction-files], que ajudam a orientar a geração de código.

Neste exercício, você vai:

- observar como as instruções do repositório e os arquivos com alcance por caminho fornecem contexto do projeto, orientações de código e padrões de documentação ao Copilot.
- criar o primeiro auxiliar de dados de filtragem usando as instruções atuais.
- adicionar um novo padrão global ao `.github/copilot-instructions.md`.
- executar novamente o mesmo prompt e confirmar se o novo padrão foi aplicado ao código gerado.
- confirmar as instruções atualizadas e a funcionalidade de filtragem em `main`.

> [!CAUTION]
> O código gerado pode não corresponder exatamente aos padrões definidos. O Copilot funciona de forma probabilística. O objetivo deste exercício é atualizar as instruções e observar como o comportamento muda, não exigir uma correspondência caractere por caractere.

## Arquivos de instruções

### Cenário

A Tailspin Toys tem padrões e requisitos para suas práticas de desenvolvimento:

- A camada de dados sempre requer testes unitários.
- A interface usa um visual escuro e moderno.
- O código inclui comentários de documentação TSDoc.
- Cada arquivo começa com um bloco de comentário que explica sua função.

Os arquivos de instruções fornecem ao Copilot as informações necessárias para seguir essas práticas.

### Instruções personalizadas

As instruções personalizadas fornecem contexto e preferências ao Copilot para que ele compreenda melhor seu estilo de código e seus requisitos. Você pode especificar convenções de programação, bibliotecas e tipos de comentários. É possível criar instruções para todo o repositório ou para tipos específicos de arquivo.

Há dois tipos principais de arquivo de instruções:

- `.github/copilot-instructions.md`: um único arquivo usado pelo Copilot em **todas** as solicitações do repositório. Escreva nele contexto comum ao projeto, como pilha tecnológica, visão geral, boas práticas e orientações globais.
- `.github/instructions/*.instructions.md`: fornece instruções para tarefas ou tipos de arquivo específicos, como linguagens, componentes de interface ou testes unitários.

> [!NOTE]
> O Copilot suporta outros formatos de instruções, como `AGENTS.md` e `CLAUDE.md`. Consulte a [referência de suporte a instruções personalizadas][custom-instructions-support].

## Explorar os arquivos de instruções neste projeto

O repositório contém um arquivo principal `copilot-instructions.md` e uma coleção de arquivos `*.instructions.md` para tarefas diferentes.

1. Abra `.github/copilot-instructions.md`.
2. Examine a breve descrição do projeto e as seções **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Observe também as instruções de **GitHub Actions Workflows** em **Code standards**.
3. Abra a pasta `.github/instructions` e examine os arquivos disponíveis para componentes Astro, a camada de dados Drizzle, testes e outros componentes.
4. Abra `.github/instructions/unit-tests.instructions.md`. O campo `applyTo` no início define um glob relativo à raiz do repositório e aplica as instruções a arquivos TypeScript correspondentes a `**/*.test.ts`.
5. Leia as instruções específicas do projeto para escrever testes unitários.
6. Abra `.github/instructions/drizzle.instructions.md` e vá ao final. Observe os links para outros arquivos de instruções e para arquivos existentes do projeto. Essa abordagem permite dividir instruções grandes em arquivos menores e reutilizáveis e indicar exemplos ao Copilot.

> [!NOTE]
> A seção **Code formatting requirements** de `copilot-instructions.md` contém padrões de código, mas ainda não inclui requisitos de documentação. Na próxima etapa, você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Criar uma branch para as alterações

Gerencie as alterações em uma branch separada.

1. Volte ao Codespace usado no exercício anterior.
2. Pressione <kbd>Control</kbd>+<kbd>\`</kbd> no Mac ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> no Windows/Linux para abrir um novo terminal.
3. Crie e selecione uma nova branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot Chat antes da atualização das instruções

> [!TIP]
> Antes dos exercícios seguintes, volte ao Codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa nova. Os modos e modelos podem variar conforme o exercício.

Para observar o efeito das instruções personalizadas, primeiro envie o prompt usando as instruções atuais. Depois, atualize as instruções e envie o mesmo prompt para comparar os resultados.

1. Feche as abas do editor usadas no exercício anterior para que o Copilot use somente o contexto necessário.
2. Abra `src/lib/publishers.ts` para indicar ao Copilot onde o auxiliar será criado.
3. No seletor de modo da visualização do Chat, selecione **Agent** para permitir que o Copilot altere arquivos.

   ![Captura do seletor de modo na visualização do Chat](../../../_images/shared-chat-mode-selector.png)

4. Digite o seguinte prompt:

   ```plaintext
   Crie ou atualize src/lib/publishers.ts com um auxiliar de acesso a dados que retorne todos os publishers com nome e ID. Aplique as alterações ao arquivo.
   ```

5. Observe o Copilot explorar o projeto e atualizar o arquivo auxiliar, os testes e outros arquivos necessários.
6. Confirme se o auxiliar proposto recebe o cliente `db` como primeiro argumento e retorna uma matriz de publishers conforme o arquivo `.github/instructions/drizzle.instructions.md`.
7. Confirme se o código proposto não contém comentários TSDoc nem cabeçalhos de arquivo.

> [!CAUTION]
> O Copilot funciona de forma probabilística e pode adicionar comentários mesmo sem as instruções. Nesse caso, ainda vale atualizar as instruções e verificar a melhora na consistência da saída.

## Adicionar novos padrões ao repositório

O `.github/copilot-instructions.md` fornece ao Copilot informações globais do projeto. Atualize-o com padrões de documentação.

1. Abra `.github/copilot-instructions.md` novamente.
2. Localize a seção **Code formatting requirements**, perto da linha 27.
3. Logo abaixo das regras existentes, adicione o seguinte Markdown:

   ```markdown
   - Todas as funções exportadas devem incluir comentários TSDoc que expliquem finalidade, parâmetros e valores de retorno.
   - Antes das instruções de importação ou do código, adicione um bloco de comentário que explique a finalidade do arquivo.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Use arquivos no nível do repositório, como `.github/copilot-instructions.md`, para instruções globais e arquivos `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas. Padrões de documentação aplicados ao projeto inteiro devem ficar no arquivo global.

## Executar novamente o prompt e observar as alterações

1. Retorne ao Copilot Chat e selecione **New Chat** para limpar o contexto da conversa.
2. Selecione `src/lib/publishers.ts` novamente.
3. Digite exatamente o mesmo prompt usado antes:

   ```plaintext
   Crie ou atualize src/lib/publishers.ts com um auxiliar de acesso a dados que retorne todos os publishers com nome e ID. Aplique as alterações ao arquivo.
   ```

4. Confirme se o início do arquivo proposto contém um bloco de comentário semelhante a:

   ```typescript
   /**
    * Auxiliares de acesso a dados de publishers da plataforma de financiamento coletivo Tailspin Toys.
    * Fornece funções para recuperar informações de publishers no banco de dados.
    */
   ```

5. Confirme se as funções propostas incluem comentários TSDoc semelhantes a:

   ```typescript
   /**
    * Retorna todos os publishers com seus respectivos ID e nome.
    *
    * @param db - Cliente do banco de dados Drizzle.
    * @returns Uma Promise que resolve para uma matriz de publishers.
    */
   ```

Você adicionou novos padrões ao projeto e aplicou essa orientação ao código real que será usado no próximo exercício.

## Confirmar as alterações nas instruções e enviar a branch

Arquivos de instruções são ativos versionados do repositório.

1. No terminal do Codespace, execute:

   ```bash
   git status
   ```

2. Prepare e confirme os arquivos relacionados:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. Envie a branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Criar e mesclar uma pull request

Depois de enviar a branch, crie uma pull request que resolva a issue relacionada às instruções.

1. Abra o Copilot Chat no Codespace.
2. Pressione <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> no Mac ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> no Windows/Linux.
3. No seletor de agentes, confirme que **Agent** está selecionado.
4. Peça ao Copilot que encontre a issue relacionada e crie a PR a partir da branch atual:

   ```plaintext
   Encontre a issue relacionada às atualizações dos arquivos de instruções. Crie uma nova PR a partir da branch atual e declare que ela resolve essa issue. Inclua a base do auxiliar de publishers preparada para o próximo trabalho de filtragem.
   ```

5. Quando o Copilot solicitar permissão para executar ferramentas do GitHub, revise o pedido e selecione **Allow**.
6. Depois que a PR existir, peça ao Copilot que a mescle em `main` e atualize sua branch local:

   ```plaintext
   Mescle esta PR em main e, depois, volte a main no repositório local e traga as alterações mais recentes.
   ```

## Resumo e próximos passos

Neste exercício, você viu como o Copilot usa arquivos de instruções no VS Code e realizou os seguintes passos:

- enviou um prompt com as instruções atuais e observou o resultado;
- adicionou padrões globais ao `.github/copilot-instructions.md`;
- repetiu o mesmo prompt e confirmou a aplicação dos padrões;
- confirmou as instruções e o auxiliar de publishers em `main`.

Em seguida, use as instruções no [modo de agente][next-lesson] para adicionar uma funcionalidade em toda a base de código.

## Recursos

- [Arquivos de instruções personalizadas do GitHub Copilot][instruction-files]
- [Práticas recomendadas para instruções personalizadas][instructions-best-practices]
- [Cinco dicas para escrever melhores instruções personalizadas][copilot-instructions-five-tips]
- [Instruções pessoais do GitHub Copilot][personal-instructions]
- [Awesome Copilot — instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
