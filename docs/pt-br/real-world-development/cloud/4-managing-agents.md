---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos dois exercícios anteriores, você pediu ao agente de nuvem do Copilot que realizasse três tarefas para melhorar a experiência do usuário e adicionar funcionalidades. O agente de nuvem trabalha de forma assíncrona e autônoma, mas monitorar o trabalho ainda é importante.

Há várias ferramentas para gerenciar tarefas atribuídas ao agente de nuvem, como a [página de agentes][agents-page] no GitHub.com. Nesse centro de controle, você pode ver todos os trabalhos de agentes que têm pull requests abertas. Também pode revisar o trabalho realizado e enviar instruções adicionais para sessões em andamento e ajustar o direcionamento.

Nesta lição, você vai:

- monitorar tarefas do agente de nuvem na página de agentes.
- solicitar recursos adicionais em uma sessão em andamento.

## Cenário

Depois de solicitar ao agente de acessibilidade a implementação do modo de alto contraste, a equipe decidiu adicionar o modo claro ao mesmo recurso. Como o site está sendo atualizado e o componente de alternância está sendo criado, faz sentido incluir o modo claro também. Envie instruções adicionais ao agente para implementar os modos claro e de alto contraste.

## Revisar tarefas do agente de nuvem do Copilot

Verifique o estado atual das tarefas atribuídas ao agente de nuvem do Copilot.

1. Vá à [página de agentes do Copilot](https://github.com/copilot/agents).
2. Examine a lista de tarefas nas áreas principal e lateral. Ela deve mostrar tarefas atribuídas ao Copilot, como:
   - atualizar a documentação do código;
   - mostrar jogos relacionados na página de detalhes;
   - adicionar modo de alto contraste ao site.
3. Selecione uma tarefa em execução e revise o que o Copilot realizou. Você pode:
   - verificar o código no repositório;
   - revisar o ambiente de trabalho criado pelo Copilot;
   - configurar servidores MCP;
   - executar várias etapas para concluir a tarefa atribuída.

> [!NOTE]
> As etapas exibidas podem variar de acordo com o estado e a abordagem escolhida pelo Copilot.

4. Examine também a janela de pull request que aparece à direita. Nela, você poderá ver a PR e os arquivos alterados.

## Enviar instruções adicionais ao agente de nuvem

Depois de verificar o trabalho atual, solicite ao agente que também adicione o modo claro enquanto implementa o modo de alto contraste.

1. Selecione a sessão em que o trabalho de modo de alto contraste está em andamento. O título exato pode variar de acordo com o nome escolhido pelo Copilot e o estado da tarefa.

    ![Sessão de acessibilidade no Mission control](../../../_images/ex6-accessibility-session.png)

2. Aguarde alguns minutos até a sessão concluir a configuração e iniciar o trabalho. Uma mensagem semelhante à seguinte indica que o trabalho começou.
3. Na caixa **Steer active session while Copilot is working**, digite:

    ```plaintext
    Já que você está criando o modo de alto contraste, também adicione o modo claro. A pessoa usuária deve poder selecionar o modo de exibição desejado, incluindo o modo claro.
    ```

    ![Captura da caixa de diálogo para orientar uma sessão ativa em uma tarefa do agente de nuvem](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe se o Copilot confirma a solicitação e a incorpora ao fluxo de trabalho.

## Permitir que o Copilot continue

Como antes, o Copilot iniciará o trabalho atualizado. Após concluir a etapa em andamento no momento em que o prompt foi enviado, ele incorporará o novo pedido ao fluxo.

Esse trabalho pode levar alguns minutos, então use esse tempo para revisar o que aprendeu até aqui.

## Resumo e próximos passos

Você conheceu a página de agentes do Copilot, o centro de controle para monitorar e orientar tarefas do agente de nuvem do Copilot. Nesse centro, é possível acompanhar todas as tarefas em andamento ou concluídas, revisar o trabalho realizado e ajustar a direção de uma sessão ativa.

Neste exercício, você:

- monitorou tarefas do agente de nuvem na página de agentes.
- solicitou uma funcionalidade adicional em uma sessão ativa.

Enquanto o Copilot continua implementando o recurso de acessibilidade, [itere sobre as pull requests criadas pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
