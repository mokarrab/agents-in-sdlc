---
title: "演習 12 - GitHub Pages でサイトをデプロイする"
description: "GitHub Copilot app を使って Pages ワークフローを設定し、プルリクエストをレビューして、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って Space Quiz を公開します。Copilot がワークフローとデプロイの準備を案内しますが、変更をレビューし、サイトが公開されていることを確認する責任はユーザーにあります。

この演習では、次を行います。

- Copilot に GitHub Pages のデプロイを設定してもらいます。
- ワークフローとプルリクエストをマージ前にレビューします。
- デプロイを追跡し、公開されたサイトを確認します。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、簡単に利用できる公開方法が必要です。GitHub Pages で単一ファイルのサイトを公開すると、サーバーやランタイム依存関係を追加せずに、公開 URL から利用できます。

## Copilot にデプロイを準備させる

> [!WARNING]
> プルリクエストの作成では、コードがコミットされてプッシュされる場合があります。次のプロンプトを送信する前に、承認設定と対象リポジトリを確認してください。**すべて承認** に設定している場合、個別の確認は表示されない可能性があります。

Copilot app の `space-quiz` セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストをレビューする

1. README はリポジトリにまだ存在しない場合だけ追加されることを確認します。
2. ワークフローのビルド、デプロイ手順、トリガー、権限など、プルリクエストの変更をレビューします。
3. マージ前のプルリクエストではなく、デフォルトブランチからデプロイすることを確認します。
4. 修正が必要な場合は依頼し、更新された差分をレビューします。マージを承認する前に、必要なプルリクエストチェックがすべて通過するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済みのプルリクエストのマージ、リポジトリの Pages 設定変更、サイト公開をエージェントに承認するものです。レビューとリポジトリ・プルリクエストの確認が完了してから送信してください。承認設定によっては、追加の確認なくこれらの操作が行われる場合があります。

レビューしたプルリクエストの番号で `<PR_NUMBER>` を置き換え、別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![3 段階の図: マージされた space-quiz のプルリクエスト、Build website、Upload artifact、Deploy to Pages の各ステップを含む GitHub Actions の Deploy website 実行の成功、yourname.github.io/space-quiz/ に公開された Space Quiz を示しています。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行が成功するまで追跡します。
2. Copilot が報告した URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages を有効にできない、またはプルリクエストをマージできない場合は、報告された具体的な手順に従います。デプロイが成功し、公開サイトが読み込まれるまで完了と扱わないでください。

## まとめと次のステップ

Space Quiz が公開サイトとして利用できるようになり、エージェントの報告だけでなくデプロイ自体も確認できました。続けて [演習 13: レビューと次のステップ][next-lesson] に進んでください。

[next-lesson]: ../13-review/
