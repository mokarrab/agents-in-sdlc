---
title: "Lição 12 - Implantar o site com o GitHub Pages"
description: "Use o aplicativo GitHub Copilot para configurar um fluxo de trabalho do Pages, revisar sua pull request e verificar o Space Quiz publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Dê ao Space Quiz uma presença pública implantando-o com o GitHub Pages. O Copilot pode preparar o fluxo de trabalho e orientar a implantação, mas você continua responsável por revisar as alterações e confirmar que o site está ativo.

Nesta lição, você vai:

- solicitar ao Copilot que configure uma implantação no GitHub Pages.
- revisar o fluxo de trabalho e a pull request antes da mesclagem.
- acompanhar a implantação e verificar o site publicado.

## Cenário

O Space Quiz já está em um repositório do GitHub, mas as pessoas ainda precisam de uma maneira simples de experimentá-lo. Publicar o site de arquivo único com o GitHub Pages o torna disponível em uma URL pública, sem adicionar um servidor ou dependência de tempo de execução.

## Solicitar que o Copilot prepare a implantação

> [!WARNING]
> Criar uma pull request pode confirmar e enviar código. Revise suas configurações de aprovação e o repositório de destino antes de enviar este prompt. Com **Approve all**, não espere uma solicitação de confirmação separada.

Na sessão do aplicativo Copilot para `space-quiz`, envie este prompt:

```plaintext
Prepare uma implantação no GitHub Pages para este repositório. Crie um fluxo de trabalho do GitHub Actions que compile o site, se necessário, e o implante no GitHub Pages depois que as alterações chegarem à branch padrão. Adicione um README que descreva o aplicativo e explique como executá-lo localmente, caso ainda não exista. Crie uma pull request com essas alterações e informe o link dela, bem como as configurações ou permissões necessárias do Pages. Não mescle, não habilite a mesclagem automática, não altere as configurações do Pages e não faça a implantação. Pare e aguarde minha revisão.
```

## Revisar o fluxo de trabalho e a pull request

1. Confirme que o README foi adicionado somente se o repositório ainda não tiver um.
2. Revise as alterações da pull request, incluindo as etapas de compilação e implantação do fluxo de trabalho, os gatilhos e as permissões.
3. Confirme que o fluxo de trabalho faz a implantação a partir da branch padrão, não de uma pull request não mesclada.
4. Solicite as correções necessárias e revise o diff atualizado. Aguarde a aprovação das verificações obrigatórias da pull request antes de autorizar a mesclagem.

## Autorizar a mesclagem e a implantação

> [!WARNING]
> O prompt a seguir autoriza o agente a mesclar a pull request revisada, alterar as configurações do Pages do repositório e publicar o site. Envie-o somente depois de concluir a revisão e confirmar o repositório e a pull request. As configurações de aprovação podem permitir essas ações sem outra solicitação de confirmação.

Substitua `<PR_NUMBER>` pelo número da pull request que você revisou e envie este novo prompt:

```plaintext
Revisei a pull request <PR_NUMBER> neste repositório e autorizo sua mesclagem e implantação. Habilite o GitHub Pages usando GitHub Actions, mescle essa pull request somente depois que as verificações obrigatórias forem aprovadas e monitore a implantação até que seja concluída. Informe a URL final do site publicado. Se você não tiver permissão para habilitar o Pages ou mesclar, diga exatamente o que eu preciso aprovar ou fazer; não informe sucesso até o site estar publicado.
```

![Diagrama de três etapas: uma pull request do space-quiz mesclada; uma execução bem-sucedida do Deploy website do GitHub Actions com as etapas Build website, Upload artifact e Deploy to Pages; e o Space Quiz publicado em yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Verificar a implantação

1. Acompanhe a execução da implantação do GitHub Actions até que ela seja concluída.
2. Abra a URL informada e confirme que o Space Quiz é carregado.

Se o agente não conseguir habilitar o Pages ou mesclar a pull request, siga as instruções específicas que ele fornecer. Não considere a tarefa concluída até que a implantação seja bem-sucedida e o site publicado seja carregado.

## Resumo e próximos passos

Seu Space Quiz agora está disponível como um site ativo, e você verificou a implantação em vez de confiar apenas no relatório do agente. Continue na [Lição 13: Revisão e próximos passos][next-lesson].

[next-lesson]: ../13-review/
