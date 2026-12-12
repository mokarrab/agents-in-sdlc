---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: agente de nuvem do Copilot →][next-lesson]

Contexto é essencial ao usar IA generativa. Quando uma tarefa deve ser realizada de uma maneira específica ou há informações de contexto que o Copilot precisa conhecer, esse contexto deve estar disponível ao Copilot. Os [arquivos de instruções][instruction-files] ajudam o Copilot a entender não apenas o que realizar, mas como realizar o trabalho.

Neste exercício, você vai:

- observar como as instruções do repositório e os arquivos de instruções com alcance por caminho fornecem contexto do projeto, orientações de código e padrões de documentação ao Copilot.
- adicionar novos padrões globais ao `.github/copilot-instructions.md`.

> [!NOTE]
> Ao contrário dos percursos de VS Code e CLI, aqui não executamos prompts lado a lado para comparar antes e depois. O agente de nuvem do Copilot processa issues do GitHub de forma assíncrona, o que dificulta uma comparação em tempo real. Mais adiante neste percurso, você verá o efeito dos arquivos de instruções ao revisar as pull requests criadas pelo agente de nuvem.

## Arquivos de instruções

### Cenário

A Tailspin Toys tem padrões e requisitos para suas práticas de desenvolvimento:

- Sempre inclua testes unitários na camada de dados.
- Use um visual escuro e moderno na interface.
- Inclua comentários de documentação TSDoc no código.
- Adicione no início de cada arquivo um bloco de comentário que explique a função desse arquivo.

Os arquivos de instruções fornecem ao Copilot as informações necessárias para seguir essas práticas.

### Instruções personalizadas

As instruções personalizadas fornecem contexto e preferências ao Copilot para que ele compreenda melhor seu estilo de código e seus requisitos. Você pode especificar convenções de programação, bibliotecas e tipos de comentários. É possível criar instruções para todo o repositório ou para tipos específicos de arquivo e tarefas.

Há dois tipos principais de arquivo de instruções:

- `.github/copilot-instructions.md`: um único arquivo usado pelo Copilot em **todas** as solicitações do repositório. Use-o para contexto e orientações comuns ao projeto em que a maioria das solicitações depende.
- `.github/instructions/*.instructions.md`: fornece instruções para tarefas ou tipos de arquivo específicos. Você pode definir orientações para linguagens como TypeScript ou Astro, componentes de interface ou testes unitários.

> [!NOTE]
> O Copilot também [oferece suporte][custom-instructions-support] a outros formatos de arquivo de instruções, como `AGENTS.md` e `CLAUDE.md`.

## Boas práticas para gerenciar arquivos de instruções

Os detalhes sobre como criar arquivos de instruções vão além do escopo deste workshop. O projeto de exemplo inclui exemplos que demonstram uma abordagem comum:

- Use `copilot-instructions.md` para informações do projeto, estrutura do projeto e padrões globais de código.
- Use arquivos `*.instructions.md` para orientações por tipo de arquivo ou tarefa, como testes unitários, componentes Astro ou a camada de dados.
- Escreva em linguagem natural, deixe as instruções claras e forneça exemplos de bom código e código a evitar.

Não existe uma única maneira correta de criar arquivos de instruções ou usar IA. Experimente e encontre a abordagem adequada ao seu projeto.

> [!TIP]
> Projetos que usam o GitHub Copilot se beneficiam de uma coleção organizada de arquivos de instruções. Explore os arquivos do projeto para ver instruções para [atualizações de interface][ui-instructions], [Astro][astro-instructions] e outras tarefas.

## Explorar os arquivos de instruções personalizadas neste projeto

O repositório contém um arquivo principal `copilot-instructions.md` e uma coleção de arquivos `*.instructions.md` para tarefas diferentes.

1. Abra `.github/copilot-instructions.md`.
2. Examine a breve descrição do projeto e as seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Observe também as instruções de **GitHub Actions Workflows** em **Code standards**.
3. Abra a pasta `.github/instructions` e examine os arquivos disponíveis para componentes Astro, a camada de dados Drizzle, testes e outros componentes.
4. Abra `.github/instructions/unit-tests.instructions.md`. O campo `applyTo` no início define um glob relativo à raiz do repositório e aplica as instruções aos arquivos TypeScript correspondentes a `**/*.test.ts`.
5. Leia as instruções específicas do projeto para escrever testes unitários.
6. Abra `.github/instructions/drizzle.instructions.md` e vá ao final. Observe links para outros arquivos de instruções e arquivos do projeto. Essa abordagem permite dividir instruções grandes em arquivos menores e reutilizáveis e indicar ao Copilot exemplos a seguir.

> [!NOTE]
> A seção **Code formatting requirements** de `copilot-instructions.md` contém padrões de código do projeto, mas ainda não inclui requisitos de documentação de código. Você adicionará regras para comentários TSDoc e cabeçalhos de arquivo na próxima etapa.

## Adicionar novos padrões ao repositório

Nesta etapa, você adicionará uma regra de projeto para inserir comentários TSDoc e cabeçalhos de arquivo no código. Essa será a única edição realizada neste exercício. Nas etapas posteriores, você atribuirá uma issue ao agente de nuvem e ele seguirá esta orientação.

Primeiro, prepare uma branch de trabalho:

1. No terminal do Codespace, crie e selecione uma nova branch.

   ```bash
   git checkout -b custom-instructions-cloud
   ```

O `.github/copilot-instructions.md` fornece ao Copilot informações globais do projeto. Atualize-o com padrões de documentação.

1. Abra `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, perto da linha 27.
3. Logo abaixo das instruções existentes, adicione o seguinte Markdown:

   ```markdown
   - Todas as funções exportadas devem incluir comentários TSDoc que expliquem finalidade, parâmetros e valores de retorno.
   - Antes das instruções de importação ou do código, adicione um bloco de comentário que explique a finalidade do arquivo.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Use um arquivo no nível do repositório, como `.github/copilot-instructions.md`, para padrões globais e arquivos `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas. Padrões de documentação aplicados ao projeto inteiro pertencem ao arquivo no nível do repositório.

## Confirmar, enviar e mesclar a atualização das instruções

O agente de nuvem lê os arquivos de instruções da branch indicada pela issue. Na próxima etapa, você atribuirá uma issue a partir de `main`, portanto o agente só poderá usar as instruções depois que a alteração estiver em `main`.

1. Prepare e confirme a alteração:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. No github.com, abra uma pull request da branch `custom-instructions-cloud` para `main` e mescle-a. Quando você atribuir uma issue na próxima etapa, o agente de nuvem terá acesso a essas instruções.

> [!TIP]
> Para manter o workshop simples, você pode trabalhar diretamente em `main` e pular a criação da branch. Incluímos esta etapa para demonstrar como isso funciona em um projeto real.

## Resumo e próximos passos

Você viu como o Copilot usa arquivos de instruções neste projeto e adicionou padrões globais ao `.github/copilot-instructions.md`. Nas próximas pull requests do agente de nuvem, você poderá observar a aplicação desses padrões.

Em seguida, [atribua sua primeira issue ao agente de nuvem do Copilot][next-lesson].

## Recursos

- [Arquivos de instruções personalizadas do GitHub Copilot][instruction-files]
- [Práticas recomendadas para arquivos de instruções][instructions-best-practices]
- [Cinco dicas para escrever melhores instruções personalizadas para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
