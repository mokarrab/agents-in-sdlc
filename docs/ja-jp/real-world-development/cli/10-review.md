---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 件のプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

継続的な Tailspin Toys ワークフロー全体で GitHub Copilot CLI を使用しました。具体的には、次を行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認してフィルター Issue を見つけた。
- 星評価を追加し、転送されたブラウザーで結果をレビューし、最初のプルリクエスト (PR) を手動でマージした。
- フィルター Issue から開始し、Plan モードでアプローチを定義し、Autopilot モードで構築し、Interactive モードでレビューした。
- カスタム指示でエージェントを案内し、既存の `quality-checks` スキルをカスタマイズして単体テスト、lint、型チェックを実行した。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を確認した。
- 品質保証 (QA) カスタムエージェントを作成して選択し、要件、カバレッジ、スキル結果、ブラウザー検証結果を評価した。
- フィルター変更全体をレビューし、フィルター PR に対して Agent Merge を承認した。
- コンテキスト、モデル、共有、任意のクラウド委任に使うスラッシュコマンドを確認した。

## 提供した成果

ワークショップには、更新済みの `main` から作成する 2 件の PR マイルストーンがあります。

1. **星評価:** 既存の `starRating` と、ゲームカードに明示的な未評価状態を表示します。
2. **フィルタリングと品質ワークフロー:** フィルター機能を実装し、指示を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルを作成し、関連テストを追加します。

フィルター機能の計画から PR 作成まで、同じ会話とブランチを使用しました。ワークショップを簡潔にするため、この作業を 1 つの PR にまとめました。

## 検証方法の違い

自動テスト、ブラウザーでの直接確認、MCP を通じた Copilot のブラウザー検証など、複数の方法でコードを確認しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA は、これらの結果と要件・テストカバレッジのレビューをまとめてから PR 作成を判断しました。

テストは実際の不足を埋めるべきです。新しいテストが不要な QA でも正しい場合があります。マージを承認する前にコードと検証結果を確認し、変更後は影響を受ける検証結果を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが作業を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。会話全体でこれらのカスタマイズを再利用し、チームのニーズに合わせて調整してください。指示は規約を定め、スキルは繰り返し可能なタスクを記述し、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールを接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った **モードとモデル**を選びます。構築前のアプローチ検討には **Plan**、集中した変更では **Interactive**、範囲が明確なタスクでは **Autopilot** を使用します。定型的な編集には高速なモデル、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同じくらいコンテキストも重要です。何を構築するか、なぜ必要か、どのように行うかを明確にすると、出力に大きな影響があります。

## さらに確認する

コアワークフローは完了しました。確認すると有用な CLI 機能は次のとおりです。

- `/review` を使い、コードレビューエージェントに変更の分析を依頼します。
- `/rubber-duck` を使い、問題を話しながら別の視点を得ます。
- `/fleet` を使い、独立したサブタスクを並列処理します。
- `/worktree` を使い、別タスクを隔離します。
- `/delegate` を使い、タスクを Copilot cloud agent に委任します。

## 次のステップ

ツールで成長するために最も効果的なのは継続して使うことです。本番コード、趣味のコード、長い間着手できずにいた小さなアプリなどで試してください。チームに学びを共有し、チームから学びを得てください。また、ドキュメントを確認してください。

ターミナルから Tailspin Toys を拡張するには、任意の [Foundry Backer Conciergeシリーズ][foundry]に進んでください。他の環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLIについて][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
