---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "フィルター機能、指示、スキル更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルター実装、指示の更新、スキル更新、品質保証 (QA) プロファイル、テストが 1 つのブランチに保存されています。これらをまとめてレビューし、プルリクエストを作成します。星評価のプルリクエスト (PR) は手動でマージしましたが、今回は **Agent Merge** に処理を任せます。

> [!NOTE]
> 通常は、機能、指示更新、スキル更新、QA エージェントを複数の PR に分けます。ワークショップを簡潔にするため、フィルター機能と品質ワークフロー全体を 1 つの会話とブランチにまとめ、この PR に含めます。

このレッスンでは、次を行います。

- Agent Merge とマージライフサイクルの自動化方法を理解します。
- 完全な機能変更と検証結果を確認します。
- フィルター PR を作成します。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

フィルターワークフロー全体で、Copilot を使って機能の計画、実装、検証を行いました。Tailspin Toys は残りの PR 作業を自動化しつつ、マージ承認を開発者の管理下に置きたいと考えています。

## Agent Merge の概要

**Agent Merge** は、プルリクエストをマージ可能な状態にする作業を自動化します。有効にすると、Copilot が失敗した継続的インテグレーション (CI) チェックの修正、レビューコメントへの対応、必要に応じたリベースなど、PR をブロックする問題を処理し、リポジトリが許可する場合は GitHub の自動マージを有効にします。

これまでの操作では、**Merge pull request** をユーザー自身が選択しました。Agent Merge にその責任を委任できます。作業をレビューし、準備ができていると判断してから Agent Merge を有効にしてください。

## Agent Merge を使って PR を管理する

コードが作成できたので、まとめてレビューし、PR を作成し、残りの処理を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力してエージェントダイアログを開きます。
3. オプション一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで新しい PR を作成します。
5. `/pr agentmerge` を使って Agent Merge を有効にします。
6. Copilot が PR の継続的インテグレーションを監視します。すべて成功するとマージを実行します。
7. "PR #14 was squash-merged successfully." のような Copilot のメッセージが表示されることを確認します。

> [!IMPORTANT]
> Agent Merge は、必須承認、ブランチ保護、マージキュー、リポジトリ設定、権限不足を回避しません。ブロックされた場合は報告された理由を確認し、リポジトリで許可されている場合はレビュー済みのマージを手動で完了します。

## まとめと次のステップ

コード生成、テストと検証、プルリクエスト処理など、開発プロセスの複数の部分を自動化しました。具体的には、次を行いました。

- Agent Merge とマージライフサイクルの自動化方法を理解した。
- 完全な機能変更と検証結果を確認した。
- フィルター PR を作成した。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認した。

次は、コンテキスト、モデル、共有、任意のクラウド委任に役立つ [Copilot CLI のスラッシュコマンド][next-lesson]をさらに確認します。

## リソース

- [Copilot CLI でプルリクエストを管理する][manage-prs]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
