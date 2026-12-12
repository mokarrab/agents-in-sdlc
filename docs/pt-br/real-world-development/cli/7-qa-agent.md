---
title: "Lição 7 - Criar e usar um agente de QA"
description: "Crie um agente personalizado de QA que combine requisitos da issue, a skill quality-checks e o Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você usou a skill `quality-checks` para executar verificações automatizadas e o Playwright MCP para observar a experiência de filtragem em um navegador. Agora você reunirá esses recursos em um agente personalizado com um processo de QA claramente definido.

Nesta lição, você vai:

- explorar como um agente personalizado trabalha com instruções, skills e ferramentas MCP.
- criar e inspecionar um perfil reutilizável de garantia de qualidade.
- selecionar o agente de QA e revisar suas conclusões em relação à issue de filtragem.

## Cenário

A Tailspin Toys deseja uma revisão consistente de requisitos, qualidade do código, verificações automatizadas, cobertura de testes e comportamento no navegador antes de abrir uma pull request (PR). Um agente personalizado pode coordenar esse processo de QA e fornecer um relatório reutilizável.

## O que é um agente personalizado?

Um agente personalizado é uma versão especializada do Copilot definida em um perfil Markdown. O perfil descreve a finalidade do agente, suas instruções e as ferramentas disponíveis. Neste workshop, você definirá uma função de QA em `.github/agents/qa.agent.md` e a selecionará no Copilot CLI.

As personalizações usadas até agora têm funções diferentes. As instruções do repositório descrevem os padrões da equipe. A skill `quality-checks` reúne verificações repetíveis. O Playwright MCP fornece ferramentas de navegador. O perfil de QA informa ao Copilot como usar esses recursos para avaliar requisitos e informar resultados. Ele não substitui esses recursos nem exige outra conversa.

## Criar o perfil de QA

Antes de abrir a PR da funcionalidade, peça ao Copilot que crie um perfil de QA reutilizável. O perfil definirá tanto as verificações realizadas pela QA quanto os limites que ela deve respeitar.

1. Volte ao seu Codespace e confirme que a conversa sobre filtragem está no modo Interactive.
2. Peça ao agente padrão que crie o novo agente personalizado:

   ```plaintext
   Crie um agente personalizado chamado QA em .github/agents/qa.agent.md. Ele deve verificar funcionalidades em relação às issues e aos requisitos acordados, seguir as instruções do repositório, executar a skill quality-checks, usar o Playwright MCP para verificar o comportamento e adicionar testes quando a cobertura estiver incompleta.

   Peça que ele informe cada requisito como aprovado, reprovado ou bloqueado, com evidências de apoio. Ele deve perguntar antes de alterar o código de implementação e não deve confirmar alterações nem abrir pull requests.

   Crie somente o perfil por enquanto, para que eu possa revisá-lo.
   ```

## Inspecionar o perfil

Antes de usar o novo agente, revise seu perfil para confirmar que o Copilot capturou o fluxo de QA pretendido e seus limites. Isso evita que um agente incompleto ou excessivamente amplo altere a funcionalidade quando você deseja apenas verificá-la.

1. Digite `/diff` e abra `.github/agents/qa.agent.md`.
2. Leia o frontmatter. O campo `description` é obrigatório; `name` é opcional, mas incluí-lo fornece ao agente um nome de exibição claro.
3. Leia as instruções do perfil e confirme que QA começa pelos requisitos, segue as instruções do repositório, executa a skill `quality-checks` e usa o Playwright MCP.
4. Confirme que QA apresenta evidências de apoio, pergunta antes de alterar o código de implementação e não confirma alterações nem abre pull requests.
5. Se o perfil gerado omitir alguma dessas responsabilidades ou limites, peça ao agente padrão que o revise antes de continuar.

## Executar QA em relação à issue

O Copilot CLI carrega os agentes do projeto quando uma conversa começa. Retome a mesma conversa sobre filtragem depois de criar o perfil e selecione QA para que ele use a issue e as decisões de planejamento já presentes no contexto.

1. Habilite o agente usando o seguinte prompt:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como você acabou de criar o agente, talvez ele não apareça na lista de agentes disponíveis. Ele está disponível, e o comando acima o ativará.

2. Use o seguinte prompt para pedir ao agente de QA que revise a funcionalidade:

   ```plaintext
   Revise a funcionalidade de filtragem em relação à issue e às decisões do nosso plano. Ela está pronta para uma PR?
   ```

3. O agente de QA começa a trabalhar!
4. Leia o relatório fornecido depois que ele concluir o trabalho!

## Resumo e próximos passos

Você adicionou uma função especialista reutilizável ao fluxo de trabalho e revisou seu trabalho. Nesta lição, você:

- explorou como um agente personalizado trabalha com instruções, skills e ferramentas MCP.
- criou e inspecionou um perfil reutilizável de garantia de qualidade.
- selecionou o agente de QA e revisou suas conclusões em relação à issue de filtragem.

Agora você tem a implementação, a atualização da skill, o perfil de QA, os testes e o relatório de verificação prontos para revisão. Em seguida, você [os reunirá em uma PR da funcionalidade e usará o Agent Merge][next-lesson].

## Recursos

- [Criar agentes personalizados para o Copilot CLI][create-agents]
- [Configuração de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
