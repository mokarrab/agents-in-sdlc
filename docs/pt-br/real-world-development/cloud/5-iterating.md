---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Neste exercício, você realizou várias tarefas com o GitHub Copilot para melhorar a experiência do usuário e adicionar funcionalidades. Solicitou ao Copilot que documentasse código, criasse a funcionalidade de jogos relacionados e implementasse funcionalidades de acessibilidade, incluindo os modos claro e de alto contraste. Agora você revisará o trabalho do Copilot e fornecerá feedback para melhorias quando necessário. Depois, solicitará que o restante da equipe revise as alterações.

### Cenário

Mesmo ao usar IA generativa, os fundamentos de projeto de software e DevOps não mudam. É necessário revisar o código gerado e seguir os processos normais de DevOps. Com isso em mente, antes de iniciar a revisão da equipe, examine como o GitHub Copilot criou documentação, funcionalidades de jogos relacionados e funcionalidades de acessibilidade.

## Segurança do agente de nuvem do GitHub Copilot

Como o agente de nuvem do Copilot trabalha de forma assíncrona sem supervisão direta, existem limitações de segurança:

- O Copilot recebe acesso somente de leitura ao repositório e acesso de escrita apenas à branch usada para escrever o código.
- O agente de nuvem cria um ambiente temporário separado no GitHub Actions.
- Fluxos de trabalho do GitHub Actions exigem aprovação humana antes da execução.
- O acesso a [recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), inclusive servidores MCP.

## Revisar a documentação gerada

Comece revisando a primeira pull request (PR) criada pelo agente de nuvem do GitHub Copilot para documentar o código. Use a interface normal de PR no github.com.

> [!NOTE]
> Ao revisar a PR, talvez apareça um aviso informando que o GitHub Copilot foi bloqueado pelo firewall. Isso é normal, pois o acesso a recursos externos é limitado por padrão, inclusive chamadas a servidores MCP. Se desejar, você pode [configurar ou desativar o firewall do agente de nuvem][agent-firewall].

1. Retorne ao repositório no github.com.
2. Selecione **Pull Requests**.
3. Abra a PR cujo título seja **Adicionar documentação ausente** ou semelhante.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, a PR será marcada como **[WIP]**. Aguarde a conclusão. Pode levar alguns minutos; use esse tempo para revisar o que aprendeu.

4. Quando a PR estiver pronta, selecione **Files changed**.

    ![Aba Files changed](../../../_images/shared-pr-files-changed.png)

5. Examine as alterações de código, incluindo os novos comentários TSDoc e outras documentações. Os resultados exatos podem variar.

   Confirme os comentários TSDoc, os padrões de TypeScript e os cabeçalhos de arquivo. Eles refletem o impacto dos arquivos de instruções vistos no Exercício 2.

6. Revise as alterações e, se estiverem corretas, retorne à aba **Conversation** e role até o final.
7. Verifique se há um fluxo de trabalho aguardando aprovação.
8. Se houver, selecione **Approve and run workflows**.

   ![Aprovação e execução de fluxos de trabalho](../../../_images/shared-approve-workflows.png)

9. Na seção de verificações da PR, confirme que o fluxo foi adicionado à fila. Sem problemas, as verificações do projeto devem passar. Isso pode levar alguns minutos.

## Solicitar alterações ao GitHub Copilot

Ao colaborar com o Copilot em uma PR, você pode mencioná-lo em comentários. Pode solicitar alterações em comentários gerais da PR ou em comentários inline no código, como faria com outra pessoa da equipe. O Copilot verifica o comentário e inicia uma nova sessão para implementar as alterações. Como os resultados são não determinísticos, não há uma frase exata garantida. Por exemplo, você pode solicitar:

- comentários no início de cada arquivo, explicando a função dele;
- comentários TSDoc para arquivos TypeScript e Astro;
- um README que descreva a estrutura do aplicativo Astro.

1. Use uma dessas ideias ou escreva outra solicitação de documentação para a base de código e adicione um comentário mencionando **@copilot**.
2. Selecione **View Session** para acompanhar o trabalho. O Copilot iniciará uma nova sessão para aplicar as atualizações.
3. Selecione **Back to pull request** para voltar à PR.

    ![Botão para voltar à pull request](../../../_images/ex7-back-to-pr.png)

4. Depois que o Copilot concluir, a PR mostrará novos commits.
5. Selecione **Files changed** e revise as alterações.

Repita até obter o resultado desejado. Quando estiver satisfeito, alterne a PR rascunho para pronta para revisão e mescle-a em `main`.

## Revisar a funcionalidade de jogos relacionados

Revise a PR criada pelo Copilot para implementar jogos relacionados na página de detalhes.

1. Retorne ao repositório no GitHub.
2. Selecione **Pull Requests**.
3. Abra a PR intitulada **Mostrar jogos relacionados na página de detalhes** ou semelhante.
4. Selecione **Files changed** e revise o código criado pelo Copilot.
5. Depois de revisar as alterações, retorne a **Conversation** e role até o final.
6. Verifique se há fluxos de trabalho aguardando aprovação.
7. Se houver, selecione **Approve and run workflows**.

   ![Aprovação e execução de fluxos de trabalho](../../../_images/shared-approve-workflows.png)

8. Confirme que as verificações da PR foram adicionadas à fila. Se estiver tudo certo, as verificações do aplicativo Astro devem passar.
9. Opcionalmente, no Codespace, selecione a branch correspondente e teste diretamente a funcionalidade. No terminal, substitua `<branch-name>` pelo nome da branch criada pelo Copilot e execute:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

O Copilot pode continuar iterando sobre a funcionalidade por meio do agente de nuvem. Por exemplo, você pode ajustar o número de jogos relacionados ou solicitar comentários em cabeçalhos de arquivo e TSDoc antes de atribuir a próxima tarefa. Adicione um comentário na aba **Conversation** mencionando **@copilot** para iniciar uma nova sessão.

## Revisar a funcionalidade de acessibilidade

Por fim, revise a funcionalidade implementada pelo agente personalizado de acessibilidade. A PR deve incluir o modo de alto contraste solicitado no Exercício 3 e o modo claro solicitado no Exercício 4.

1. Retorne ao repositório no GitHub.
2. Selecione **Pull Requests**.
3. Abra a PR intitulada **Adicionar modo de alto contraste ao site** ou semelhante.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, a PR será marcada como **[WIP]**. Aguarde a conclusão.

4. Selecione **Files changed** e revise o código criado pelo Copilot.
5. Confirme especialmente:
   - componente de interface que alterna os modos;
   - uso de localStorage para preservar a preferência;
   - alterações de CSS ou estilos para os modos claro e de alto contraste;
   - atributos de acessibilidade, como ARIA e navegação por teclado;
   - código JavaScript/TypeScript que gerencia a troca de modo.

6. Depois de revisar as alterações, volte a **Conversation** e role até o final.
7. Confirme se há fluxos de trabalho aguardando aprovação.
8. Se houver, selecione **Approve and run workflows**.

   ![Aprovação e execução de fluxos de trabalho](../../../_images/shared-approve-workflows.png)

9. Opcionalmente, selecione a branch no Codespace e teste a funcionalidade diretamente:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Depois, inicie o aplicativo e teste os modos claro e de alto contraste no navegador. Atualize a página e confirme que as preferências são mantidas.

O agente personalizado de acessibilidade orienta o Copilot a seguir boas práticas de acessibilidade. Se houver preocupações ou melhorias adicionais, solicite alterações em um comentário mencionando **@copilot**, como nas PRs anteriores.

## Exercício opcional - Continuar delegando

Você pode delegar tarefas reais do backlog ao agente de nuvem e se concentrar em outras atividades. Para praticar, registre outras issues no repositório e atribua-as ao Copilot. Exemplos:

- adicionar um formulário de interesse de apoiador à página de detalhes;
- implementar paginação na página de listagem;
- adicionar validação de entrada e tratamento de erros aos auxiliares de acesso a dados.

## Resumo

Você concluiu o percurso do agente de nuvem. Nesta lição, você:

- **revisou os arquivos de instruções personalizados incluídos no repositório** e confirmou o efeito deles nas respostas do agente.
- **atribuiu issues ao agente de nuvem do GitHub Copilot** e observou a configuração do ambiente e o planejamento assíncrono.
- **criou e usou um agente personalizado de acessibilidade** para adicionar os modos claro e de alto contraste.
- **usou a página de agentes do Copilot como centro de controle** e monitorou e orientou a sessão de acessibilidade.
- **revisou e iterou sobre pull requests do agente de nuvem**, mencionando **@copilot** e aprovando fluxos de trabalho.

## Revisão e próximos passos

Você concluiu o percurso do agente de nuvem. Para continuar aprendendo, explore os próximos workshops de outros ambientes:

- 🖥️ **[Percurso de VS Code](../../vscode/)** — explore o modo de agente do Copilot Chat e a integração MCP no IDE.
- 💻 **[Percurso de CLI](../../cli/)** — use os modos Plan e Autopilot, agent skills, agente personalizado de QA, Playwright MCP, Agent Merge e `/delegate` opcional para revisar e entregar duas alterações pelo terminal.

Você também pode tentar no seu repositório:

- atribuir ao agente de nuvem uma issue de refatoração ou expansão da cobertura de testes;
- criar um agente personalizado para outra área de especialização;
- configurar `copilot-setup-steps.yml` para outra pilha tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o fluxo de configuração do agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem do Copilot][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
