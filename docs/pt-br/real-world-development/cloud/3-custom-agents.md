---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] do GitHub Copilot permitem criar assistentes especializados em tarefas ou áreas específicas do fluxo de desenvolvimento. Ao definir um agente como um arquivo Markdown na pasta `.github/agents` do repositório, você pode fornecer instruções focadas, boas práticas, padrões de código e conhecimento de domínio para que o Copilot execute determinados tipos de trabalho de forma mais eficaz. As equipes podem organizar conhecimentos especializados em agentes reutilizáveis, como um agente que aplica regras de acessibilidade, segue as [WCAG][wcag], aplica práticas de segurança ou mantém padrões consistentes de testes.

Os agentes personalizados são definidos em arquivos Markdown na pasta `.github/agents` do projeto ou na pasta global `~/.copilot/agents`. Cada arquivo deve conter, no mínimo, frontmatter YAML com `name` e `description`, seguido de um prompt Markdown que define o comportamento, o conhecimento e as instruções do agente.

### Agentes personalizados e agent skills

Agentes personalizados e [agent skills][agent-skills-concept] têm algumas funções que se sobrepõem. Ambos são definidos principalmente em arquivos Markdown e informam à IA como realizar uma tarefa. Em termos simples, **agentes personalizados são trabalhadores, e skills são ferramentas**.

Os agentes personalizados têm sua própria janela de contexto e podem coordenar skills ou outros agentes ao realizar o trabalho. Neste exercício, o agente personalizado de acessibilidade revisa e atualiza o site segundo as orientações de acessibilidade. Como parte da tarefa, ele pode chamar uma skill de fluxo de pull request ou uma skill que execute e gerencie testes.

> [!NOTE]
> Não existe uma única maneira correta de criar agentes personalizados. Como em outras tarefas com IA, teste e faça melhorias iterativas de acordo com o ambiente e o cenário.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Neste exercício, você vai:

- observar como agentes personalizados são definidos.
- atribuir uma tarefa a um agente personalizado.

## Cenário

A Tailspin Toys quer garantir que todas as pessoas possam usar a plataforma de financiamento coletivo, independentemente de capacidade visual ou preferências. Comentários recentes indicam que o contraste entre texto e fundo não é suficiente e que algumas pessoas têm dificuldade para ler o tema escuro atual. A equipe de design pediu a implementação de um modo de alto contraste que possa ser ativado ou desativado pelo usuário.

Como a acessibilidade é importante, a equipe quer implementar essa funcionalidade o mais rápido possível. Você usará um agente personalizado para criar a funcionalidade.

## Revisar o agente personalizado de acessibilidade

Já existe um agente personalizado preparado para tarefas de acessibilidade. Revise seu conteúdo para entender como ele orienta o Copilot.

No Codespace, abra o arquivo do agente personalizado de acessibilidade:

1. Abra `.github/agents/accessibility.md`.
2. Confira os campos YAML `name` e `description`.

> [!CAUTION]
> Agentes personalizados exigem frontmatter com `name` e `description`.

3. Examine as seções seguintes e confirme que elas incluem:
   - responsabilidades principais ao gerar código para um site acessível;
   - boas práticas de acessibilidade;
   - exemplos de código HTML, CSS e JavaScript;
   - problemas e erros comuns.

## Criar uma issue e atribuí-la ao Copilot

O Mission control é o espaço central para trabalhar com todos os agentes e tarefas do ambiente. Você pode atribuir trabalho ao agente de nuvem do Copilot, monitorar o progresso e enviar instruções adicionais. Primeiro, atribua ao agente de acessibilidade a tarefa de implementar o modo de alto contraste.

1. Vá ao repositório.
2. Selecione a aba **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Em **Title**, digite `Adicionar modo de alto contraste ao site`.
6. Em **Description**, cole:

    ```plaintext
    Adicione um modo de alto contraste ao site. O modo deve incluir uma opção que as pessoas possam ativar ou desativar e deve ser salvo no localStorage do navegador.
    ```

7. Selecione **Create**.
8. Na barra lateral direita, selecione **Assign to Copilot**.
9. Na lista, selecione **Accessibility agent**.

    ![Atribuição do agente de acessibilidade à issue do modo de alto contraste](../../../_images/ex5-select-custom-agent.png)

10. Selecione **Assign**.
11. O Copilot começará a trabalhar em segundo plano.

## Resumo e próximos passos

Os [agentes personalizados][custom-agents] do GitHub Copilot são assistentes especializados em tarefas e áreas específicas. Com eles, você pode transformar conhecimentos e padrões da equipe em uma forma reutilizável que orienta o Copilot a executar determinados tipos de trabalho com mais eficácia.

Neste exercício, você:

- viu como agentes personalizados são definidos.
- atribuiu uma tarefa a um agente personalizado.

Enquanto o Copilot implementa o modo de alto contraste, siga para [monitorar e orientar as sessões dos agentes][next-lesson].

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar agentes personalizados em uma organização][org-custom-agents]
- [Preparar agentes personalizados em uma empresa][enterprise-custom-agents]

---

| [← Lição anterior: Agente de nuvem do GitHub Copilot][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
