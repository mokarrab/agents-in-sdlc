---
title: "レッスン 2 - 星評価を追加する: 最初の変更"
description: "Copilot CLI を使ってゲームカードを小さく変更し、転送されたブラウザーで確認し、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールして会話を試したところで、プロジェクトへの最初の変更を行います。変更は小さくします。ゲームにはデータ上の星評価があり、詳細ページにも表示されています。しかし、ホームページのゲームカードにはタイトル、カテゴリー、発行元、説明しか表示されていません。エージェントに既存の評価をカードに表示させ、変更をレビューし、最初のプルリクエストとしてマージします。

このレッスンでは、次を行います。

- 機能ブランチで、目的を絞った Copilot 会話を開始します。
- エージェントにプロジェクトへの小さな変更を依頼します。
- `/diff` を使って変更をレビューします。
- 転送されたブラウザーでアプリを実行し、変更を確認します。
- 最初のプルリクエストを作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、詳細ページで確認できます。ですが、ホームページのゲームカードにはタイトル、カテゴリー、発行元、説明しか表示されません。ウォームアップとして、エージェントに各カードへ既存の評価を表示させます。これは小さく独立した変更で、最初のセッションに適しています。

## 会話の構成

**会話**では、Copilot CLI とタスクについて作業します。Copilot app と違い、通常の CLI 会話では、専用の worktree を作成せず、ターミナルで現在チェックアウトしているリポジトリと Git ブランチを使用します。保存した会話では後から同じ議論を再開できますが、ファイルとブランチはディスク上の通常の Git 状態として残ります。

会話には主に次の 3 要素があります。エージェントへの指示と応答、プロジェクトを調査・編集するエージェントのツール操作、`/diff` で確認できる変更です。

## 会話を開始して変更を依頼する

新しい会話を開始し、機能の実装を始めます。

1. Codespace に戻ります。
2. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
3. 開いていない場合は、次のコマンドで Copilot を起動します。

   ```bash
   copilot --yolo
   ```

4. `/new` スラッシュコマンドを使用し、<kbd>Enter</kbd> を押して新しいセッションを開始します。
5. 次のプロンプトを使って変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot がプロジェクトを調査し、ゲーム詳細の表示に使用するファイルを特定して、必要なコードを作成します。これで Copilot CLI を使って新機能を追加できました。

## 差分をレビューする

小さな変更でも、マージ前にすべての AI 生成変更をレビューする必要があります。Copilot CLI で変更を確認します。

1. `/diff` を入力し、変更されたファイルをすべて確認します。
2. 評価がある場合はゲームカードに数値が表示され、`starRating` が `null` の場合は `No rating yet` が表示されることを確認します。
3. 両方の状態をテストでカバーしていることを確認します。
4. Copilot が実行したチェックの結果を確認し、失敗があれば修正を依頼します。
5. レビューが完了したら、<kbd>Esc</kbd> を押して差分画面を終了します。

> [!NOTE]
> Copilot を含む生成 AI は確率的に動作するため、コードは例と完全には一致しない場合があります。実装の一致ではなく、動作をレビューしてください。

## 変更を確認する

コードを読むだけで動作を仮定してはいけません。Copilot にウェブサイトの起動を依頼し、Codespaces が転送するブラウザーで更新された UI を確認します。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能と報告したら、**Open in Browser** を選択します。
3. ゲームカードの評価が 5 点満点で表示されることを確認します。
4. Copilot に戻り、起動したサーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初のプルリクエストを作成してマージする

機能を作成できたので、プロジェクトへ新しいコードをマージするためにプルリクエスト (PR) を作成します。

1. デフォルトエージェントに変更のコミットを依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create` を入力します。Copilot CLI は既存のコミットをプッシュして PR を作成し、PR の URL を表示します。
3. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、Copilot CLI に表示された URL を選択して PR を開きます。
4. 変更されたファイルとチェックをレビューします。
5. 準備ができたら、**Merge pull request** を選択し、マージを確認します。
6. Codespace に戻り、`/exit` を使って Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## まとめと次のステップ

GitHub Copilot CLI を使って最初の変更を提供できました。具体的には、次を行いました。

- 機能ブランチで目的を絞った Copilot 会話を開始した。
- エージェントにゲームカードへの小さな変更を依頼した。
- `/diff` を使って変更をレビューした。
- 転送されたブラウザーでアプリを実行し、星評価を確認した。
- 最初のプルリクエストを作成してマージした。

次は、[フィルター機能の Issue から開始し、Plan モードと Autopilot モードを使用][next-lesson]して、より大きな機能を構築します。

## リソース

- [GitHub Copilot CLIについて][about-copilot-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
