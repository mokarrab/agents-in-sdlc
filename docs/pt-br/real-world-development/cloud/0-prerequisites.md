---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de começar os exercícios do agente de nuvem do Copilot, prepare o ambiente necessário. Crie uma cópia do repositório Tailspin Toys e abra um [Codespace][codespaces]. Você usará esse ambiente para editar arquivos de instruções e revisar os resultados criados pelo agente de nuvem.

## Configurar o repositório de prática

Use o [repositório de modelo][template-repository] para criar uma cópia do repositório em que escreverá o código. O novo repositório contém todos os arquivos necessários para os exercícios.

1. Em uma nova janela do navegador, vá ao [modelo da Tailspin Toys][tailspin-template].
2. Na página do repositório de prática, selecione **Use this template** e, depois, **Create a new repository** para criar uma cópia.

    ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver participando de um workshop conduzido pelo GitHub ou pela Microsoft, siga as instruções da pessoa mentora. Caso contrário, crie o novo repositório em uma organização em que você possa usar o GitHub Copilot.

    ![Tela de configuração do repositório criado a partir do modelo](../../../_images/ex0-repository-settings.png)

4. Anote o caminho do repositório criado (**organization-or-user-name/repository-name**) para consultá-lo posteriormente.

## Criar um Codespace

Agora, execute os exercícios em um Codespace.

O [GitHub Codespaces][codespaces] é um ambiente de desenvolvimento baseado em nuvem que permite escrever, executar e depurar código no navegador. Ele oferece um IDE completo, compatível com várias linguagens de programação, extensões e ferramentas.

1. Vá ao repositório que você acabou de criar.
2. Selecione o botão verde **Code**.

    ![Seleção do botão Code](../../../_images/ex0-code-button.png)

3. Selecione a aba **Codespaces** e, depois, o botão **+** para criar um novo Codespace.

    ![Criação de um novo Codespace](../../../_images/ex0-create-codespace.png)

A criação do Codespace leva alguns minutos, mas é muito mais rápida do que instalar todos os serviços manualmente. Enquanto espera, você pode explorar outros recursos do GitHub Copilot, que veremos nas próximas etapas.

> [!CAUTION]
> Você reutilizará o Codespace nos exercícios seguintes. Mantenha-o aberto nesta aba do navegador por enquanto.

> [!NOTE]
> Este workshop foi configurado para ser executado em um Codespace ou em um [dev container][dev-containers] local. Ambos fornecem os pré-requisitos necessários para uma experiência tranquila. Para executar localmente, abra o repositório clonado no VS Code e, quando solicitado, selecione **Reopen in Container**. O VS Code criará o mesmo dev container usado pelo Codespace.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Resumo

Você criou uma cópia do repositório de prática e começou a preparar um Codespace. Nesse ambiente, trabalhará com o agente de nuvem do Copilot.

## Próximos passos

Adicione instruções personalizadas que o agente de nuvem seguirá. Continue no [Exercício 1 - Instruções personalizadas][next-lesson].

## Recursos

- [Visão geral do GitHub Codespaces][codespaces]
- [Criar um repositório a partir de um modelo][template-repository]
- [Primeiros passos com Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
