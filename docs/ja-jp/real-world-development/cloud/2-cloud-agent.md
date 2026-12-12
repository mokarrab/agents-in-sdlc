---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩む組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がないためバックログに残っている機能リクエストなどがあります。GitHub Copilot の cloud agent は、コード更新や機能追加などのタスクを自律的に実行します。作業完了後は、人がレビューできる draft PR を生成します。これにより、定型作業を委任し、開発を加速しながら、開発者がより大きな課題に集中できます。

Copilot cloud agentで次を確認します。

- コード生成用環境のカスタマイズ。
- 操作を安全に実施すること。
- 範囲を明確にした Issue の重要性。
- Issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toysには対応が必要な技術的負債があります。最初のサイト作成を依頼した請負業者がドキュメントを適切な状態にしておらず、実質的にドキュメントが不足しています。最初のステップとして、アプリケーションのエクスポート関数すべてに TSDoc ドキュメントコメントを追加します。

また、デザインチームはゲームの発見体験を改善したいと考えています。各ゲームの詳細ページで、同じカテゴリーの関連ゲームを表示し、ユーザーが次のゲームを見つけられるようにすることを求めています。現時点では洗練された実装は不要で、UX の受入テストに使える状態で十分です。これはブロッカーですが、現時点では優先度が高い課題もあります。

これらは優先度が下がりやすいタスクで、Copilot cloud agent に割り当てるのに適しています。cloud agent は非同期に作業し、開発者は他の作業に集中できます。作業完了後に Copilot の変更をレビューし、期待どおりか確認します。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、複数の方法で作業を依頼できます。割り当て後、Copilot は進捗を追跡する draft PR を作成し、環境をセットアップしてタスクに着手します。作業中または完了後にセッションを確認でき、レビュー可能になった提案に対してプルリクエストで通知が届きます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考えることを省略できません。見た目が単純な操作でも詳細を確認すると複雑になるため、[Copilot cloud agent のタスク範囲は慎重に定義][cloud-agent-best-practices]してください。AIペアプログラマーとして扱い、段階的に作業し、学び、実験しながら調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習ではカスタム指示と Copilot の案内方法を確認しました。カスタム指示のハンズオンを完了していれば `.github/copilot-instructions.md` の動作を確認済みです。未完了の場合は、作業を割り当てる前にリポジトリの instruction ファイルを読み、効果を後で確認できるようにします。

GitHub リポジトリの Web UI または実行中の Codespaceで、次のファイルを開いてください。

- `.github/copilot-instructions.md` - TypeScript規約と TSDoc ドキュメントコメントの期待事項を示す **Code standards** セクションを確認します。
- `.github/instructions/unit-tests.instructions.md` - `**/*.test.ts` ファイルに指示をスコープする `applyTo` フロントマターを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てる際に、生成されたプルリクエストの TSDoc コメント、TypeScript規約、コメントヘッダーを確認します。後の演習でも再度確認します。

## Copilot cloud agent の開発環境をセットアップする

作成者にかかわらずコード作成には、通常、特定の環境とセットアップスクリプトが必要です。タスクを Copilot に割り当てる場合も同じです。Copilot はソフトウェアエンジニアと同様の方法で作業します。

Cloud agent は作業環境に [GitHub Actions][github-actions]を使用します。[セットアップワークフロー][setup-workflow]を作成すると、作業開始前の環境をカスタマイズできます。このワークフローは `.github/workflows/copilot-setup-steps.yml` に設定します。必要な開発ツールと依存関係を利用できるようになります。ラボでは事前に設定し、Node.js、プロジェクト依存関係、エンドツーエンドテスト用ブラウザー、単一の Astro アプリに対応した移行済み・シード済み SQLite データベースを利用できるようにしています。

```yaml
name: "Copilot Setup Steps"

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

このファイルは通常の GitHub ワークフローに似ていますが、重要な点があります。

- `copilot-setup-steps`という単一ジョブを含みます。Copilot が PR の作業を開始する前に GitHub Actions で実行されます。
- リポジトリの **Actions** タブからワークフローを手動実行できる `workflow_dispatch` トリガーがあります。Copilot を待たずにセットアップの成功をテストできます。

## ドキュメントを追加する

ドキュメントは重要ですが、多くのプロジェクトでは古くなっているか、まったくありません。生産性を下げ、コードベースの保守や新しい開発者の参加を難しくする技術的負債です。Copilot はドキュメント作成を得意とするため、これは cloud agent に割り当てるのに適した Issue です。バックグラウンドで必要なドキュメントを生成します。後の演習で作業をレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** を `Code lacks documentation` に設定します。
6. **Description** を次に設定します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択します。

   ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

   ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` に類似したタイトルの、新しく生成されたプルリクエスト (PR) を開きます。PRが表示されない場合は、数分待ってブラウザーを更新します。
12. 数分後、Copilot が todo リストを作成していることが確認できます。

> [!NOTE]
> Copilot の todo リストが PR に表示されるまで数分かかる場合があります。環境を作成し、ワークフローを実行し、プロジェクトを分析し、問題への最適なアプローチを判断しています。

13. リストと実行予定のタスクを確認します。
14. PR のタイムラインを下へスクロールし、Copilot が作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot セッションビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を見るにはブラウザーの更新が必要な場合があります。

16. ライブセッションをスクロールして、Copilot がコードを調査し、状態を理解し、計画を検討し、コードを作成する様子を確認します。

作業には数分かかります。Copilot cloud agent の主な利点は、タスクを非同期に実行できるため、別の作業に集中できることです。この機能を活用し、別のタスクを cloud agent に割り当て、アプリケーションに機能を追加するコード作成に集中します。

## ゲーム詳細ページに関連ゲームセクションを追加する

前述のとおり、GitHub Copilot cloud agent の利点は作業分割です。一方を担当している間に別の作業を任せられます。デザインチーム向けの関連ゲームセクションは短時間で完了するかもしれませんが、その時間を別の作業に使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** を `Show related games on the game details page` に設定します。
6. **Description** を次に設定します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択します。

   ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

割り当て直後、Issue の最初のコメントに 👀 が表示され、Copilot が作業中であることを示します。

![Copilot が目の絵文字で作業中を示す](../../../_images/ex4-issue-eyes-emoji.png)

Copilot が 2 件目の依頼を作業しています。Copilot cloud agent はソフトウェアエンジニアと同様に作業するため、常時監視する必要はなく、完了後にレビューします。次はカスタムエージェントの作成と使用に進みます。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot cloud agent][copilot-agents]を確認しました。cloud agent に Issue を割り当てると、非同期で作業できます。技術的負債への対応、新機能の作成、フレームワーク移行の支援に利用できます。

確認した概念は次のとおりです。

- コード生成用環境のカスタマイズ。
- 操作を安全に実施すること。
- Issue を明確な範囲に定義すること。
- Issue を Copilot に割り当てること。

cloud agent がバックグラウンドで作業する間、カスタムエージェントの作成と使用に進めます。[Copilot cloud agent は MCP サーバーも使用][cloud-agent-mcp]でき、前のモジュールで確認したカスタム指示を利用できます。

## リソース

- [Copilot cloud agentについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agentセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
