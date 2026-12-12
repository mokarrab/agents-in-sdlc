---
title: "レッスン 7 - QA エージェントを作成して使用する"
description: "Issue の要件、quality-checks スキル、Playwright MCP を組み合わせる QA カスタムエージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` スキルで自動チェックを実行し、Playwright MCP を使ってブラウザーでフィルター体験を確認しました。次は、明確に定義された QA プロセスを持つカスタムエージェントにこれらの機能をまとめます。

このレッスンでは、次を行います。

- カスタムエージェントが指示、スキル、MCPツールと連携する仕組みを確認します。
- 再利用可能な品質保証プロファイルを作成して確認します。
- QA エージェントを選択し、フィルター Issue に照らして結果をレビューします。

## シナリオ

Tailspin Toys は、プルリクエスト (PR) を作成する前に、要件、コード品質、自動チェック、テストカバレッジ、ブラウザー動作を一貫してレビューしたいと考えています。カスタムエージェントは QA プロセスを調整し、再利用可能なレポートを提供できます。

## カスタムエージェントとは

カスタムエージェントは、Markdown プロファイルで定義される Copilot の専門的なバージョンです。プロファイルには目的、指示、利用可能なツールを記述します。このワークショップでは `.github/agents/qa.agent.md` に QA 役割を定義し、Copilot CLI で選択します。

これまで使用したカスタマイズには、それぞれ異なる役割があります。リポジトリ指示はチームの規約を定めます。`quality-checks` スキルは繰り返し可能なチェックをまとめます。Playwright MCP はブラウザーツールを提供します。QA プロファイルは、これらの機能を使って要件を評価し、結果を報告する方法を Copilot に伝えます。既存機能を置き換えたり、別の会話を必要としたりしません。

## QA プロファイルを作成する

機能の PR を作成する前に、再利用可能な QA プロファイルを作成します。QA が実行するチェックと守るべき範囲を定義します。

1. Codespace に戻り、フィルター会話が Interactive モードであることを確認します。
2. デフォルトエージェントに新しいカスタムエージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使用する前に、意図した QA ワークフローと制約が反映されていることを確認します。検証のみを目的としているときに、エージェントが機能を変更しないようにします。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. フロントマターを確認します。`description` は必須です。`name` は任意ですが、エージェントに明確な表示名を与えます。
3. プロファイルの指示を読み、QA が要件から開始し、リポジトリ指示に従い、`quality-checks` スキルを実行し、Playwright MCP を使用することを確認します。
4. QA が検証結果を報告し、実装コードの変更前に確認し、コミットやプルリクエスト作成を行わないことを確認します。
5. 責任または制約が不足している場合は、続行前にデフォルトエージェントへ修正を依頼します。

## Issue に対して QA を実行する

Copilot CLI は会話開始時にプロジェクトエージェントを読み込みます。プロファイル作成後に同じフィルター会話を再開し、QA を選択して Issue と計画判断をコンテキストに使えるようにします。

1. 次のプロンプトでエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成したばかりなので、利用可能エージェントの一覧にまだ表示されない場合があります。エージェントは作成済みなので、上記のコマンドで有効化できます。

2. 次のプロンプトを使い、QA エージェントに機能のレビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントが作業を開始します。
4. 完了後に提示されるレポートを確認します。

## まとめと次のステップ

ワークフローに再利用可能な専門エージェントを追加し、その作業をレビューしました。このレッスンでは、次を行いました。

- カスタムエージェントが指示、スキル、MCPツールと連携する仕組みを確認した。
- 再利用可能な品質保証プロファイルを作成して確認した。
- QA エージェントを選択し、フィルター Issue に照らして結果をレビューした。

実装、スキル更新、QA プロファイル、テスト、検証レポートがレビュー可能な状態になりました。次は、[機能 PR にまとめて Agent Merge を使用][next-lesson]します。

## リソース

- [Copilot CLI 用カスタムエージェントを作成する][create-agents]
- [カスタムエージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
