---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] do GitHub Copilot permitem criar assistentes especializados em tarefas ou áreas específicas do fluxo de desenvolvimento. Ao definir um agente como um arquivo Markdown na pasta `.github/agents` do repositório, você pode fornecer instruções focadas, boas práticas, padrões de código e conhecimento de domínio para que o Copilot realize certos tipos de trabalho com mais eficácia. As equipes podem organizar conhecimentos especializados em agentes reutilizáveis, como um agente que aplica regras de acessibilidade, segue as [WCAG][wcag], aplica práticas de segurança ou mantém padrões consistentes de testes.

Os agentes personalizados são definidos em arquivos Markdown na pasta `.github/agents` do projeto ou na pasta global `~/.copilot/agents`. Cada arquivo contém frontmatter YAML com `name` e `description`, seguido de um prompt Markdown que define o comportamento, o conhecimento e as instruções do agente.

### Agentes personalizados e agent skills

Agentes personalizados e [agent skills][agent-skills-concept] têm algumas funções que se sobrepõem. Ambos são definidos principalmente em Markdown e informam à IA como realizar uma tarefa. Em termos simples, **agentes personalizados são trabalhadores, e skills são ferramentas**.

Os agentes personalizados têm sua própria janela de contexto e podem coordenar skills ou outros agentes ao realizar o trabalho. Neste exercício, o agente personalizado de acessibilidade revisa e atualiza o site segundo as orientações de acessibilidade. Como parte da tarefa, ele pode chamar uma skill de fluxo de pull request ou uma skill que execute e gerencie testes.

> [!NOTE]
> Não existe uma única maneira correta de criar agentes personalizados. Como em outras tarefas com IA, teste e faça melhorias iterativas de acordo com o ambiente e o cenário.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Neste exercício, você vai:

- revisar um agente personalizado de acessibilidade já existente.
- usar esse agente no Copilot Chat para implementar o modo de alto contraste.

## Cenário

A Tailspin Toys quer garantir que todas as pessoas possam usar a plataforma de financiamento coletivo, independentemente de capacidade visual ou preferências. Comentários recentes indicam que o contraste entre texto e fundo não é suficiente e que algumas pessoas têm dificuldade para ler o tema escuro atual. A equipe de design pediu a implementação de um modo de alto contraste.

Como a acessibilidade é importante, a equipe quer implementar essa funcionalidade o mais rápido possível. Você usará um agente personalizado para gerar o trabalho.

## Revisar o agente personalizado de acessibilidade

Já existe um agente personalizado preparado para tarefas de acessibilidade. Revise seu conteúdo para entender como ele orienta o Copilot.

No Codespace, abra o terminal e crie uma nova branch a partir de `main` para o trabalho de acessibilidade. A PR da filtragem será tratada separadamente no Exercício 3.

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abra `.github/agents/accessibility.md`.
2. Confira os campos YAML `name` e `description`.

> [!CAUTION]
> Agentes personalizados exigem frontmatter com `name` e `description`.

3. Examine as seções seguintes e confirme que elas incluem:
   - responsabilidades principais ao gerar código para um site acessível;
   - boas práticas de acessibilidade;
   - exemplos de código HTML, CSS e JavaScript;
   - problemas e erros comuns.

## Usar um agente personalizado no Copilot Chat

O seletor de agente na parte inferior da visualização do Copilot Chat no VS Code lista todos os agentes personalizados definidos em `.github/agents`. Ao selecionar um agente personalizado, você inicia uma sessão de chat que usa as instruções e ferramentas desse agente.

> [!TIP]
> Antes de iniciar o exercício, volte ao Codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa nova.

1. Na visualização do Chat, confirme que **Agent** está selecionado no seletor de agente.

   ![Captura do seletor de agente na visualização do Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione o seletor de agente abaixo da visualização do Chat. O agente ativo padrão é **default**.
3. Na lista de agentes disponíveis, selecione **Accessibility agent**.
4. Envie ao agente o seguinte prompt:

   ```plaintext
   Adicione um modo de alto contraste ao site. O modo deve incluir uma opção que as pessoas possam ativar ou desativar e deve usar o localStorage do navegador para manter a configuração depois que a página for recarregada.
   ```

5. O Copilot Chat explorará a base de código, sugerirá alterações e as aplicará aos arquivos do projeto. Cada alteração aparece no chat junto ao caminho do arquivo e a um diff para revisão.
6. Depois que as alterações forem aplicadas, a indicação **Files changed** será atualizada com a lista de arquivos modificados pelo agente.

> [!NOTE]
> Esse trabalho pode levar alguns minutos. O Copilot modifica efetivamente o repositório e pode editar componentes Astro, CSS, testes relacionados e outros arquivos.

No próximo exercício, você revisará o trabalho em andamento e poderá ajustar a direção dele.

## Resumo e próximos passos

Os [agentes personalizados][custom-agents] do GitHub Copilot são assistentes especializados em tarefas e áreas específicas. Com eles, você pode transformar conhecimentos e padrões da equipe em agentes reutilizáveis que ajudam o Copilot a trabalhar de forma mais eficaz.

Nesta lição, você viu:

- como agentes personalizados são definidos;
- como usar um agente personalizado no modo de agente do Copilot Chat.

Em seguida, [monitore e oriente o trabalho do agente][next-lesson], revise as alterações e peça que ele também adicione o modo claro.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]
- [Agentes personalizados no awesome-copilot][awesome-copilot-agents]

---

| [← Lição anterior: Testar com o Playwright MCP][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
