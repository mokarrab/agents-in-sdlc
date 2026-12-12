---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Quase nenhuma organização está livre de dívidas técnicas. Isso pode incluir problemas de segurança pendentes, código legado que precisa ser atualizado ou funcionalidades solicitadas que ficaram no backlog por falta de tempo. O agente de nuvem do GitHub Copilot pode executar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Ao concluir o trabalho, ele abre uma PR rascunho para revisão humana. Assim, você pode delegar tarefas tediosas e manter o processo de desenvolvimento avançando enquanto se concentra em problemas maiores.

Neste exercício, você usará o agente de nuvem do Copilot para:

- personalizar o ambiente de geração de código.
- garantir que o trabalho seja realizado com segurança.
- entender a importância de issues com escopo claro.
- atribuir uma issue ao Copilot.

## Cenário

A Tailspin Toys tem dívidas técnicas pendentes. A empresa contratada que criou o site inicial não documentou o código de forma adequada. Primeiro, você quer adicionar comentários TSDoc a todas as funções exportadas da aplicação.

A equipe de design também quer melhorar a experiência de busca de jogos. Cada página de detalhes de um jogo deve mostrar jogos relacionados, ou seja, outros jogos da mesma categoria. Essa implementação não precisa ser sofisticada, apenas suficiente para realizar testes de experiência do usuário. Como há outras prioridades mais urgentes no momento, essa tarefa ficou em espera.

Esse tipo de trabalho que perde prioridade facilmente é adequado ao agente de nuvem do Copilot. A pessoa desenvolvedora pode se concentrar em outras tarefas enquanto o agente de nuvem trabalha de forma assíncrona. Mais tarde, você retorna, revisa o resultado e confirma se ele atende aos requisitos.

## Introdução ao agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot][copilot-agents] pode trabalhar em segundo plano de forma semelhante a uma pessoa desenvolvedora. Você pode solicitar trabalho por meio de uma [issue do GitHub atribuída ao Copilot][assign-issue]. Quando ela é atribuída, o Copilot cria uma pull request rascunho para acompanhar o progresso, prepara o ambiente e começa a trabalhar. Você pode acompanhar a sessão do Copilot enquanto ela estiver em andamento ou depois de concluída. Quando o resultado estiver pronto para revisão, o Copilot o marcará na pull request.

## Importância de instruções com escopo claro

O GitHub Copilot não é mágico. Não há como evitar o processo de raciocínio. Embora uma tarefa pareça simples, ela pode ser complexa ao ser examinada em detalhes. Por isso, [delimite com cuidado o trabalho atribuído ao agente de nuvem][cloud-agent-best-practices]. Aborde-o como faria com uma pessoa parceira de programação por IA: aplique etapas, aprenda, experimente e ajuste. Mesmo com IA generativa, os fundamentos do desenvolvimento de software continuam os mesmos.

## Instruções personalizadas deste repositório

No exercício anterior, você viu instruções personalizadas e como elas orientam o Copilot. Depois de concluir o exercício, já deve ter usado `.github/copilot-instructions.md`. Caso ainda não tenha feito isso, leia os arquivos de instruções incluídos no repositório antes de atribuir trabalho ao agente de nuvem. Agora, você precisa apenas ler os arquivos para poder observar o efeito deles depois.

No editor ou na interface web do GitHub, abra:

- `.github/copilot-instructions.md`, incluindo a seção **Code standards** com regras de TypeScript e requisitos de comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md`, incluindo como o frontmatter `applyTo` aplica instruções a arquivos `**/*.test.ts`.

Na próxima seção, ao atribuir ao agente de nuvem a issue `Código carece de documentação`, confirme que a pull request inclui comentários TSDoc, padrões de TypeScript e cabeçalhos de arquivo. Você observará isso em exercícios posteriores.

## Configurar o ambiente de desenvolvimento do agente de nuvem

Para escrever código, normalmente é necessário preparar o ambiente e executar scripts de configuração que confirmem o estado inicial. O Copilot funciona de maneira semelhante a uma pessoa engenheira de software, inclusive ao receber uma tarefa.

O agente de nuvem usa o [GitHub Actions][github-actions] como ambiente de trabalho. Antes de iniciar uma tarefa, você pode configurar um [fluxo de trabalho especial de configuração][setup-workflow] em `.github/workflows/copilot-setup-steps.yml` para fornecer ferramentas e dependências necessárias. Este workshop já inclui essa configuração para garantir uma execução tranquila. Ela prepara Node.js, as dependências do projeto, os navegadores para testes ponta a ponta e um banco SQLite com migrações e dados iniciais necessários ao aplicativo Astro único usado pelo Copilot.

```yaml
name: "Copilot Setup Steps"

# Você pode executar as etapas de configuração diretamente na aba Actions do repositório.
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Set up the database
        run: npm run db:setup
```

Como outros arquivos de fluxo de trabalho do GitHub, há alguns aspectos importantes:

- Existe uma única tarefa chamada `copilot-setup-steps`, executada pelo GitHub Actions antes que o Copilot comece a trabalhar em uma pull request.
- O gatilho `workflow_dispatch` permite executar o fluxo diretamente na aba **Actions** do repositório. Isso permite confirmar que o fluxo funciona antes que o Copilot comece uma tarefa.

## Adicionar documentação

Todos sabem que documentação é importante, mas a maioria dos projetos contém informações desatualizadas ou não contém documentação alguma. Essa dívida técnica permanece sem solução e reduz a produtividade, dificulta a manutenção da base de código e a integração de novas pessoas desenvolvedoras. O Copilot também é útil para documentação, portanto essa tarefa pode ser delegada ao agente de nuvem.

1. Em uma nova aba do navegador, vá ao repositório no github.com.
2. Selecione a aba **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Em **Title**, digite `Código carece de documentação`.
6. Em **Description**, cole:

    ```plaintext
    Nossa organização exige comentários TSDoc úteis em funções e métodos. Infelizmente, as atualizações recentes não seguiram esse padrão. Precisamos atualizar o código existente para incluir comentários que esclareçam o comportamento.
    ```

7. Selecione **Create**.
8. Na barra lateral direita, selecione **Assign to Copilot**.

    ![Atribuição do Copilot à issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.
10. Selecione a aba **Pull Requests**.
11. Abra a nova PR. O título pode ser parecido com `[WIP]: Corrigir documentação ausente`. Se a lista ainda não mostrar uma PR nova, aguarde e atualize o navegador.
12. Depois de alguns minutos, confira se o Copilot criou uma lista de tarefas.

> [!NOTE]
> Pode levar alguns minutos até a lista de tarefas aparecer na PR. Nesse período, o Copilot prepara o ambiente, executa o fluxo de trabalho descrito, analisa o projeto e encontra uma maneira de resolver o problema.

13. Revise a lista e as ações que o Copilot pretende realizar.
14. Role pela linha do tempo da PR e confirme que o Copilot informou que começou a trabalhar na issue.
15. Selecione **View session**.

    ![Botão para visualizar a sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Pode ser necessário atualizar a janela para ver a indicação mais recente.

16. Role pela sessão em tempo real para observar o processo de resolução do problema pelo Copilot.

Essa tarefa pode levar alguns minutos. A principal vantagem do agente de nuvem é trabalhar de forma assíncrona, permitindo que a pessoa desenvolvedora continue outra atividade. Aproveite esse recurso atribuindo outra tarefa ao agente de nuvem enquanto adiciona uma funcionalidade ao aplicativo.

## Adicionar uma seção de jogos relacionados à página de detalhes

Outro benefício do agente de nuvem do Copilot é permitir a divisão do trabalho. A pessoa usuária pode se concentrar em uma tarefa enquanto o Copilot realiza outra. Mesmo que adicionar jogos relacionados não seja uma tarefa demorada, esse tempo pode ser usado em outra atividade. Vamos atribuir esta tarefa ao agente de nuvem.

1. Retorne ao repositório no github.com.
2. Selecione **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Em **Title**, digite `Mostrar jogos relacionados na página de detalhes`.
6. Em **Description**, cole:

    ```markdown
    Queremos ajudar as pessoas usuárias a descobrir mais jogos mostrando jogos relacionados em cada página de detalhes. A equipe de design quer testar a experiência do usuário e realizar testes de aceitação. Os requisitos são:

    - Adicionar um auxiliar de acesso a dados em `src/lib/` que retorne outros jogos da mesma categoria que um jogo especificado, excluindo o próprio jogo.
    - Exibir uma seção "Jogos relacionados" na página de detalhes usando esse auxiliar.
    - Tratar o caso em que não existam jogos relacionados.
    - Adicionar testes unitários para o novo auxiliar.
    - Garantir que todos os testes passem antes de criar a PR.
    ```

7. Selecione **Create**.
8. Na barra lateral direita, selecione **Assign to Copilot**.

    ![Atribuição do Copilot à issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

Depois de algum tempo, o primeiro comentário da issue mostrará um indicador de que o Copilot está trabalhando nela.

Agora o Copilot está processando sua segunda solicitação. Como o agente de nuvem trabalha como uma pessoa engenheira de software, você não precisa observar continuamente. Quando ele concluir, você revisará os resultados. Agora vamos analisar agentes personalizados.

## Resumo e próximos passos

Você conheceu o [agente de nuvem do GitHub Copilot][copilot-agents]. Ao atribuir issues a ele, o trabalho é realizado de forma assíncrona. Você pode pedir ao Copilot que resolva dívidas técnicas, adicione novas funcionalidades ou migre código entre frameworks.

Neste exercício, você:

- personalizou o ambiente de geração de código.
- confirmou como o trabalho é realizado com segurança.
- compreendeu a importância de issues com escopo claro.
- atribuiu issues ao Copilot.

Enquanto o agente de nuvem trabalha em segundo plano, crie e use agentes personalizados. O [agente de nuvem do Copilot também pode usar servidores MCP][cloud-agent-mcp], assim como as instruções personalizadas vistas nos módulos anteriores.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir uma issue do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o fluxo de configuração do agente de nuvem][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
