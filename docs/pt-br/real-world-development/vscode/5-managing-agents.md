---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

Ao usar o GitHub Copilot no modo de agente, ele trabalha de forma autônoma para explorar a base de código, sugerir alterações, editar arquivos e executar comandos. O Copilot Chat do VS Code mostra em tempo real todas as chamadas de ferramentas e edições de arquivos realizadas no computador. Você pode revisar as edições em diffs e aceitar ou desfazer alterações individuais. Sem sair do editor, também pode enviar prompts de acompanhamento para orientar a conversa, ajustar o trabalho ou ampliar o escopo.

Neste exercício, você vai:

- monitorar o trabalho do agente de acessibilidade em tempo real.
- revisar e aceitar as edições propostas.
- pedir ao agente que adicione o modo claro durante a sessão.

## Cenário

O agente personalizado de acessibilidade usado no [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Enquanto o trabalho avança, a equipe de design fez um pedido adicional: ela também quer um modo claro para as pessoas que acham o tema padrão muito escuro. Em vez de iniciar uma nova conversa, envie instruções à sessão em andamento para ampliar o trabalho.

## Monitorar o progresso do Copilot

A visualização do Copilot Chat mostra cada etapa realizada pelo agente: arquivos consultados, comandos executados e edições sugeridas. As alterações de arquivo aparecem no chat com diffs e controles **Keep**/**Undo**.

1. Retorne à visualização do Copilot Chat usada no Exercício 4.
2. Durante o trabalho do agente, role pelo chat e observe as chamadas de ferramenta. Você verá leituras de arquivos, edições e comandos de terminal solicitados.
3. Quando o agente sugerir uma edição de arquivo, um diff aparecerá no chat.
   - Selecione **Keep** para aceitar.
   - Selecione **Undo** para desfazer e pedir ao agente que tente novamente.
4. Você também pode abrir a indicação **Files changed** na parte superior do Chat para consultar todos os arquivos modificados nesta sessão.

> [!NOTE]
> Quando uma ferramenta solicita autorização, como para executar um comando no terminal, o agente pausa e mostra uma solicitação **Allow**. Revise o comando antes de permitir.

5. Aguarde o agente concluir a implementação do modo de alto contraste. O Copilot exibirá uma mensagem final resumindo as alterações.

## Pedir ao agente que adicione o modo claro

Depois de concluir o modo de alto contraste, continue a mesma conversa para adicionar o modo claro. Isso preserva o contexto dos componentes existentes, estilos e uso de localStorage.

1. Na entrada do Copilot Chat, envie este novo prompt:

   ```plaintext
   Muito bem! Agora adicione um modo claro junto ao modo de alto contraste. O modo claro deve persistir no localStorage da mesma maneira e ficar disponível na mesma área da interface. As pessoas usuárias devem poder ativar o modo de alto contraste e o modo claro de forma independente.
   ```

2. Observe o agente revisar as alterações anteriores e sugerir a funcionalidade do modo claro.
3. Como no modo de alto contraste, revise as novas edições e selecione **Keep** ou **Undo** em cada diff.
4. Se o agente seguir uma direção que não corresponda ao que você deseja, selecione **Stop** ao lado da entrada do Chat para interromper o trabalho e forneça instruções adicionais.

> [!TIP]
> Acrescentar instruções a uma sessão em andamento é mais rápido do que começar do zero. Prompts de acompanhamento podem ajustar detalhes, como simplificar CSS ou usar variáveis CSS em vez de duplicar seletores, mudar a direção, como integrar o modo claro ao painel de configurações existente, ou ampliar o escopo, como adicionar atalhos de teclado aos dois modos.

## Revisar o conjunto de alterações

Antes de confirmar o trabalho, faça uma verificação rápida de tudo que o agente alterou.

1. Abra a visualização **Source Control** no VS Code.
2. Revise a lista completa de arquivos modificados. Deve haver componentes Astro, estilos e testes relacionados.
3. Abra alguns arquivos e examine os diffs. Confirme a aplicação de padrões de acessibilidade do agente personalizado, como atributos ARIA, navegação por teclado, HTML semântico e persistência no localStorage.
4. Quando estiver satisfeito, prepare e confirme as alterações no painel Source Control. Você publicará o trabalho na [próxima lição][next-lesson].

## Resumo e próximos passos

Você usou o modo de agente do Copilot Chat para monitorar e orientar uma sessão em andamento. Reviseu edições de arquivos, aceitou ou desfiz alterações e enviou um prompt de acompanhamento para ampliar o trabalho sem perder o contexto.

Nesta lição, você:

- monitorou o trabalho do agente em tempo real;
- aceitou ou desfiz edições individuais;
- ajustou a direção do agente com prompts de acompanhamento.

Em seguida, [itere sobre o trabalho criado pelo Copilot][next-lesson] e revise as alterações geradas por agentes neste percurso.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo de agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
