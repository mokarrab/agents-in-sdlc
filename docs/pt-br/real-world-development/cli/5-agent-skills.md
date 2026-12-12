---
title: "Lição 5 - Personalizar e usar uma skill de verificações de qualidade"
description: "Explore a skill quality-checks existente, personalize o formato do relatório e use-a para validar a filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Há mais em escrever código do que apenas escrever código. Pudemos validar manualmente que o código funciona e usamos arquivos de instruções para garantir que ele siga nossos padrões. E quanto aos testes, ao lint e às demais etapas da integração contínua (CI)?

Para esse tipo de tarefa, as **agent skills** são a melhor opção! Skills ajudam o Copilot a entender como executar corretamente operações como estas.

Nesta lição, você vai:

- explorar a skill `quality-checks` existente.
- personalizar o formato dos resultados.
- recarregar e executar a skill.

## Cenário

A Tailspin Toys usa a skill `quality-checks` para testes unitários, lint e verificações de tipos. A equipe quer melhorar o relatório para facilitar a leitura dos resultados.

## Instruções, scripts e recursos

As agent skills empacotam instruções reutilizáveis para tarefas, scripts executáveis e recursos de suporte que um agente carrega sob demanda. Na essência, são uma pasta com o nome da skill e um arquivo Markdown chamado `SKILL.md`. O Markdown contém frontmatter com nome e descrição para definir o que é a skill, uma visão geral do que ela faz e orientações sobre quando deve ser chamada. A pasta também pode conter subpastas com scripts e outros recursos que a skill usa quando chamada.

> [!NOTE]
> Pastas e arquivos adicionais não são obrigatórios em uma skill. A skill `quality-checks` da Tailspin Toys contém apenas `SKILL.md`, pois usa os comandos existentes do projeto.

As skills podem residir na pasta `.github/skills` de um projeto para se tornarem um recurso compartilhado pela equipe ou na pasta de skills do usuário em `~/.copilot/skills`.

## Explorar a skill

Vamos explorar a skill criada pela equipe da Tailspin Toys para executar testes unitários, lint e verificações de tipos, chamada `quality-checks`.

1. Volte ao seu Codespace. No editor do Codespaces, abra `.github/skills/quality-checks/SKILL.md`.
2. Leia o `name` e o `description` no início. A descrição ajuda o Copilot a entender quando chamar a skill.
3. Leia as instruções e observe como elas orientam o Copilot no processo de teste e lint.
4. Observe que a skill ainda não contém uma seção **Results output formatting**.

## Executar a skill antes de fazer uma alteração

As skills podem ser chamadas diretamente pelo Copilot CLI ou por meio de linguagem natural. Vamos pedir ao Copilot que execute as três verificações da skill.

1. Volte à conversa sobre filtragem no modo Interactive.
2. Use o seguinte prompt:

   ```plaintext
   Execute a skill quality-checks para testes unitários, lint e verificações de tipos.
   ```

3. Observe o relatório no final.

## Personalizar o relatório

Ótimo, gostaríamos de um relatório melhor que informe o que foi executado, se teve êxito e o que as ferramentas realmente informaram. Vamos atualizar a skill para criar esse relatório!

1. Volte a `.github/skills/quality-checks/SKILL.md`.
2. Adicione a seguinte seção ao final do arquivo:

   ```markdown
   ## Formatação da saída dos resultados

   Ao concluir, informe cada comando executado e se ele passou, falhou ou foi bloqueado. Inclua contagens de testes, durações, erros, avisos e outras métricas somente quando a ferramenta os informar. Identifique a próxima ação para qualquer falha ou bloqueio e nunca descreva uma verificação ignorada ou incompleta como aprovada.
   ```

3. O arquivo é salvo automaticamente.

## Executar a skill atualizada

Depois de fazer a alteração, vamos vê-la em ação! O Copilot CLI pode recarregar skills editadas sem reiniciar a conversa.

1. Digite:

   ```plaintext
   /skills reload
   ```

2. Use exatamente o mesmo prompt de antes:

   ```plaintext
   Execute a skill quality-checks para testes unitários, lint e verificações de tipos.
   ```

3. Observe o relatório no final e compare-o com o primeiro relatório.

## Resumo e próximos passos

Você personalizou e usou uma agent skill existente. Nesta lição, você:

- explorou a skill `quality-checks` para testes unitários, lint e verificações de tipos.
- personalizou o formato dos resultados.
- recarregou e executou a skill.

Essa alteração acompanhará a filtragem na PR da funcionalidade. Em seguida, você permitirá que o Copilot interaja diretamente com o site [por meio do servidor Playwright MCP][next-lesson].

## Outros exemplos de skills

Esses exemplos da comunidade são referências, não tarefas adicionais:

- [Especificação de Agent Skills][skill-spec]
- [Fluxo de contribuição: `make-repo-contribution`][contribution-example]
- [Documentos de requisitos: `prd`][prd-example]
- [Diagramas e um script de exportação incluído: `drawio`][drawio-example]
- [Testes de aplicativos web: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
