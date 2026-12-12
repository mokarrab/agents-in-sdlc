---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、ユーザー体験の改善と機能追加という 3 件のタスクを Copilot cloud agent に依頼しました。cloud agent は非同期・自律的に動作しますが、タスクを監視できることも重要です。

GitHub.com の[エージェントページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがあります。この Mission control では、オープンなプルリクエスト (PR) を持つすべてのエージェントタスクを確認できます。実行された操作を確認し、進行中のセッションを方向付けできます。

このレッスンでは、次を行います。

- エージェントページで cloud agent のタスクを監視します。
- 実行中のセッションを方向付けして追加機能を依頼します。

## シナリオ

高コントラストモードの作成をエージェントに依頼した後、チームはライトモードも追加した方がよいと判断しました。サイトのスタイル更新と切り替え機能の追加が進行中だったため、ライトモードも含めることが妥当でした。エージェントに高コントラストとライトモードの両方を追加するよう方向付けます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てられたタスクの現在の状態を確認します。

1. [Copilot エージェントページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインのタスク一覧を確認します。割り当てたタスクが表示されます。たとえば、次があります。
   - コードベースのドキュメント更新。
   - ゲーム変更用 API の生成。
   - ウェブサイトへの高コントラストモード追加。
3. 実行中のタスクを 1 件選択します。Copilot が実行したタスクを確認します。たとえば、次があります。
   - リポジトリからコードをチェックアウトする。
   - Copilot の作業環境を作成する。
   - MCP サーバーをセットアップする。
   - 割り当てられたタスクを完了するための各ステップを実行する。

> [!NOTE]
> 表示されるステップは、Copilot の作業状態と採用したアプローチによって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。監視のために PR と変更されたファイルを確認できます。

## cloud agent を方向付けする

アクティブなタスクを確認できたので、Copilot が高コントラストモードに取り組む間、ライトモード切り替えも追加するよう依頼します。

1. 高コントラストモードの追加に関するセッションを選択します。タイトルは Copilot が使用する名前と作業状態によって異なります。

   ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップ完了と作業開始を示すまで数分間セッションを確認します。次に似たメッセージが表示されたら開始しています。
3. **Steer active session while Copilot is working** ダイアログで、次のプロンプトを追加します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Mission control ダイアログがハイライトされたエージェントページの cloud agent タスク画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、作業フローに反映する様子を確認します。

## Copilot に作業を任せる

前回と同様に、Copilot が更新されたタスクに取り組みます。メッセージ送信時に進行中だったステップの完了後、新しい依頼をフローに組み込みます。

前回と同様に数分かかるため、ここで一時停止し、これまでに学び確認した内容を振り返るのに適しています。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent タスクを監視・案内する中央ハブである Copilot エージェントページを確認しました。Mission control でアクティブタスクと完了タスクを追跡し、作業をレビューし、実行中のタスクを方向付けて範囲を調整したり追加案内を与えたりできます。

確認した概念は次のとおりです。

- Mission control とエージェントページで cloud agent のタスクを監視した。
- 実行中のセッションを方向付けて追加機能を依頼した。

Copilot がアクセシビリティ機能の実装を完了する間、次は [Copilot が作成したプルリクエストの反復改善][next-lesson]に進みます。

## リソース

- [Copilot エージェントページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
