---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de começar os exercícios do VS Code, prepare o ambiente necessário. Crie uma cópia do repositório Tailspin Toys e abra um [Codespace][codespaces]. Depois, confirme que o GitHub Copilot Chat funciona no editor.

## Configurar o repositório de prática

Use o [repositório de modelo][template-repository] para criar uma cópia em que escreverá o código. O novo repositório contém todos os arquivos necessários.

1. Em uma nova janela do navegador, vá ao [modelo da Tailspin Toys][tailspin-template].
2. Na página do repositório de prática, selecione **Use this template** e, depois, **Create a new repository** para criar uma cópia.

    ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver participando de um workshop conduzido pelo GitHub ou pela Microsoft, siga as instruções da pessoa mentora. Caso contrário, crie o novo repositório em uma organização em que você possa usar o GitHub Copilot.

    ![Tela de configuração do repositório criado a partir do modelo](../../../_images/ex0-repository-settings.png)

4. Anote o caminho do repositório criado (**organization-or-user-name/repository-name**) para consultá-lo posteriormente.

> [!NOTE]
> **Backlog pronto**
>
> Quando você cria o repositório a partir do modelo, o backlog de issues do GitHub é criado automaticamente. Você usará essas issues ao longo do workshop e não precisará registrá-las manualmente.

## Criar um Codespace

Agora, execute os exercícios em um Codespace.

O [GitHub Codespaces][codespaces] é um ambiente de desenvolvimento baseado em nuvem que permite escrever, executar e depurar código no navegador. Ele oferece um IDE completo, compatível com várias linguagens de programação, extensões e ferramentas.

1. Vá ao repositório recém-criado.
2. Selecione o botão verde **Code**.

    ![Seleção do botão Code](../../../_images/ex0-code-button.png)

3. Selecione a aba **Codespaces** e, depois, o botão **+** para criar um novo Codespace.

    ![Criação de um novo Codespace](../../../_images/ex0-create-codespace.png)

A criação do Codespace pode levar alguns minutos, mas é muito mais rápida do que instalar todos os serviços manualmente. Enquanto espera, você pode explorar outros recursos do GitHub Copilot, que veremos nas próximas etapas.

> [!CAUTION]
> Você reutilizará o Codespace nos exercícios seguintes. Mantenha-o aberto nesta aba do navegador por enquanto.

> [!NOTE]
> Este workshop foi configurado para ser executado em um Codespace ou em um [dev container][dev-containers] local. Ambos fornecem os pré-requisitos necessários para uma experiência tranquila. Para executar localmente, abra o repositório clonado no VS Code e, quando solicitado, selecione **Reopen in Container**. O VS Code criará o mesmo dev container usado pelo Codespace.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Usar o GitHub Copilot Chat e o modo de agente

Para usar o modo de agente do GitHub Copilot Chat, a extensão GitHub Copilot Chat deve estar instalada no IDE. Ela normalmente já está disponível em um GitHub Codespace.

> [!TIP]
> Se a extensão GitHub Copilot Chat não estiver instalada, [instale-a pelo Visual Studio Code Marketplace][copilot-chat-extension]. Como alternativa, abra a visualização Extensions no Visual Studio Code, procure por **GitHub Copilot Chat** e selecione **Install**.

Depois de instalar a extensão, talvez seja necessário autenticar sua conta do GitHub.

1. Volte ao Codespace.
2. Se o Copilot Chat não estiver visível à direita do editor, selecione o ícone **Copilot Chat** na parte superior do Codespace.
3. Na janela do Copilot Chat, digite uma mensagem como `Hello world` e pressione <kbd>Enter</kbd>. Isso ativa o Copilot Chat.
4. Se você ainda não estiver autenticado, será solicitado que faça login na conta do GitHub. Siga as instruções para autenticar.

    ![Exemplo do prompt de autenticação do Copilot Chat](../../../_images/ex1-copilot-authentication.png)

5. Depois da autenticação, a janela do Copilot Chat será exibida.

## Resumo

Você criou uma cópia do repositório de prática e preparou um Codespace para escrever código.

## Próximos passos

Informe ao Copilot as regras do projeto por meio das [Instruções personalizadas no Exercício 1][next-lesson].

## Recursos

- [Visão geral do GitHub Codespaces][codespaces]
- [Criar um repositório a partir de um modelo][template-repository]
- [Primeiros passos com Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
