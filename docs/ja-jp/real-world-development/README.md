---
title: "実践的な開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成されたアプリケーション、共有バックログを使い、ソフトウェア開発ライフサイクル全体で GitHub Copilot を学びます。課題の計画、コードの作成、動作のテスト、プルリクエストのレビュー、エージェントを使った作業管理を反復的に行います。

## シナリオ

あなたは、ボードゲームをクラウドファンディングで支援する架空の企業 Tailspin Toys の新しい開発者です。チームのバックログは GitHub Issue として登録済みで、フィルターやページネーションなどの機能追加に加え、アクセシビリティやコーディング規約の改善も含まれています。

## 作業環境を選ぶ

GitHub Copilot は、どの作業環境でも利用できます。使用したい環境に合わせてワークショップを選びます。各ワークショップには専用のセットアップがあり、共通の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使用します。Plan モード、Autopilot モード、指示、スキル、カスタムエージェント、Playwright MCP、Agent Merge、便利なスラッシュコマンドを使います。

### [GitHub Copilot app][app]

複数のエージェントセッションを並行して実行し、セッションモードを切り替え、Canvas で共同作業し、GitHub Issue とプルリクエストを管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub Issue を非同期エージェントに割り当てます。作業を案内し、進捗を監視し、エージェントが作成するプルリクエストをレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使用します。エディターを離れずに Copilot Chat のエージェントモード、MCP サーバー、カスタムエージェントを使います。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
