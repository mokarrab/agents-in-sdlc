---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Copilot CLI のモード、カスタマイズ、MCPツール、プルリクエスト自動化を学びながら、Tailspin Toys の 2 つの変更を作成、検証、提供します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** は、ターミナルで GitHub Copilot をエージェント型コーディングアシスタントとして利用できるようにします。コードベースを調査し、コードを生成し、コマンドを実行し、外部ツールに接続できます。コマンドラインだけで完結するため、グラフィカルエディターに切り替えずに作業を続けられます。

ワークショップでは、次のような Tailspin Toys の継続したワークフローに沿って進めます。

1. GitHub Codespaces でプロジェクトを準備し、Copilot CLI をインストールして操作に慣れます。
2. 星評価の変更を行い、ブラウザーで確認して、最初のプルリクエストを手動でマージします。
3. フィルター機能の Issue を基に、Plan モードでアプローチを定義し、Autopilot モードで構築し、Interactive モードでレビューします。
4. リポジトリの指示を更新し、フィルター機能に適用します。
5. 既存の `quality-checks` スキルをカスタマイズし、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルター機能を確認します。
7. 品質保証 (QA) カスタムエージェントを作成し、要件、カバレッジ、検証結果をレビューします。
8. フィルター機能の変更全体をレビューし、Agent Merge を使ってフィルター機能の PR を処理します。
9. コンテキスト、モデル、共有、任意のクラウド委任に便利なスラッシュコマンドを確認します。

ワークショップを集中させるため、星評価とフィルター機能の 2 件の PR を作成します。フィルター機能と品質ワークフローは、指示の更新、スキル更新、QA プロファイル、テストを含めて、1 つの会話とブランチで進めます。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと codespace を作成する |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証する |
| [2. 星評価を追加する: 最初の変更][ex2] | 最初の変更 | カードに既存の評価と未評価の表示を追加し、最初の PR をマージする |
| [3. エージェントモード: Plan と Autopilot][ex3] | エージェントモード | Issue からフィルター機能を計画し、Autopilot で構築し、Interactive モードでレビューする |
| [4. カスタム指示で Copilot を案内する][ex4] | コンテキスト | リポジトリの指示を確認、更新し、フィルター機能に適用する |
| [5. quality-checks スキルをカスタマイズして使用する][ex5] | 繰り返し可能なチェック | 既存スキルを確認、レポート形式を変更し、プロジェクトチェックを実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザー観察 | CLI に MCP を設定し、ブラウザーでフィルター機能を確認する |
| [7. QA エージェントを作成して使用する][ex7] | 要件とカバレッジ | 専門プロファイルを作成し、最終的な検証結果を収集する |
| [8. 機能の PR を作成してマージする][ex8] | レビューとマージ | 完成した変更をレビューし、PR を作成して Agent Merge を使用する |
| [9. GitHub Copilot CLI のスラッシュコマンド][ex9] | CLI 機能 | コンテキスト、モデル、共有、任意のクラウド委任を確認する |
| [10. まとめと次のステップ][ex10] | 概要 | ワークフローと再利用可能なカスタマイズを振り返る |
| [任意: Foundry を組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログに基づいたエージェントを構築してデプロイし、Web サイトに接続する |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] ターミナル / コマンド ライン操作の基本的な知識
- [ ] インストール済みで設定済みの Git

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、code review、Copilot CLI の機能が含まれているため、すべての harness を完了できます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を有効にしていることを確認してください。

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
