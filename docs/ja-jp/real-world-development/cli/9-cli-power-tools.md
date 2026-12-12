---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキスト管理、モデル選択、セッション共有、任意のクラウド委任に使うスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLIツールと同様に、GitHub Copilot CLIには操作用のスラッシュコマンドが多数あります。高度な機能、内部情報、追加設定を利用できます。これまで `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などのコマンドを使いました。ここでは、他に便利なコマンドをいくつか確認します。

このレッスンでは、次を行います。

- `/context` と `/compact` を使って Copilot の会話コンテキスト管理を確認します。
- `/model` を使って利用可能なモデルを確認します。
- `/share` がセッションをエクスポートまたは共有する方法を学びます。
- 並列作業、worktree、クラウドエージェントへの委任に使える任意コマンドを確認します。

## シナリオ

CLI ワークフローのコア部分は完了しました。次は、コンテキスト管理、モデル切り替え、セッション共有、任意の [Copilot cloud agent][about-cloud-agent]への委任など、追加機能を確認します。

## Copilot CLI のコンテキストを確認する

大規模または複雑なタスクでは、モデルのコンテキストウィンドウ上限に達する場合があります。Copilot CLI は必要に応じて会話を自動圧縮し、スラッシュコマンドで確認または手動圧縮できます。

1. Codespace に戻り、まだ開いていない場合はリポジトリルートから Copilot CLI を起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム指示、ツール、メッセージ、空き領域へのコンテキストの振り分けを確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. 再度 `/context` を入力して結果を比較します。会話がすでに小さい場合は大きな変化がないことがあります。

> [!NOTE]
> Copilot CLI はコンテキストウィンドウが満杯になると会話を自動圧縮します。圧縮のタイミングを自分で選ぶには `/compact` を使用します。無関係なタスクに切り替えて新しい会話を開始する場合は、`/clear` または `/new` を使用します。

## モデルを選択する

モデルごとに得意分野が異なるため、開発者の好みも異なります。Copilot CLI では利用可能なモデルを一覧表示し、使用するモデルを選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用情報を確認します。
3. 現在のモデルを維持するか、別のモデルを選択するか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力し、学びを共有することで、AIツールの使い方を改善できます。`/share` コマンドは、セッションを Markdown または HTML ファイルにエクスポートし、共有リンクを作成し、GitHub gist を公開できます。

1. `/help` を入力し、インストール済みバージョンで利用できる `/share` オプションを確認します。
2. このセッションを共有する場合は、ローカル Markdown エクスポートの `/share file` など、目的に合う保存先を選びます。
3. 他者に送信または公開する前に、エクスポート内容を確認します。セッションエクスポートには、プロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有を許可していないリポジトリや会話の内容は公開しないでください。

## 任意: 並列化または委任する

ワークショップのコア部分は完了しました。Copilot CLI には、より大きなタスク向けのコマンドがあります。

- `/fleet` は、独立したサブタスクをサブエージェントに分割し、並列実行します。
- `/worktree` は、別タスク用の隔離された Git worktree を作成します。
- `/delegate` は、タスクを Copilot cloud agent に送ります。agent は非同期で作業し、プルリクエストを作成する場合があります。

これらのコマンドは任意です。追加の worktree やリモート作業を作成する場合があります。試す前に、範囲を明確にした新しいタスクを開始し、通常のワークフローで結果をレビューしてください。非同期エージェント作業を詳しく理解するには、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

Copilot CLI のスラッシュコマンドを使うと、設定、セッション共有、内部の動作確認ができます。このレッスンでは、次を行いました。

- `/context` と `/compact` を使って Copilot の会話コンテキスト管理を確認した。
- `/model` を使って利用可能なモデルを確認した。
- `/share` がセッションをエクスポートまたは共有する方法を学んだ。
- 並列作業、worktree、クラウドエージェントへの委任に使える任意コマンドを確認した。

Copilot CLIにはまだ多くのスラッシュコマンドがあり、確認できる内容もあります。[学んだことを振り返り][next-lesson]、学習を続けるための次のステップを確認しましょう。

## リソース

- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agentについて][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
