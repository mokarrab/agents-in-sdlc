---
title: "レッスン 5 - quality-checks スキルをカスタマイズして使用する"
description: "既存の quality-checks スキルを確認し、レポート形式をカスタマイズし、フィルター機能の検証に使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以上に多くの作業があります。コードが動作することを手動で検証し、指示ファイルで規約に従うことも確認できます。しかし、テスト、lint、継続的インテグレーション (CI) のその他の作業はどうでしょうか。

こうしたタスクには **エージェントスキル**が最適です。スキルは、テストなどの操作を適切に実行する方法を Copilot に伝えます。

このレッスンでは、次を行います。

- 既存の `quality-checks` スキルを確認します。
- 結果の形式をカスタマイズします。
- スキルを再読み込みして実行します。

## シナリオ

Tailspin Toys は、単体テスト、lint、型チェックに `quality-checks` スキルを使用します。チームは結果を読みやすくするためにレポートを改善したいと考えています。

## 指示、スクリプト、リソース

エージェントスキルは、再利用可能なタスク指示、実行可能なスクリプト、補助リソースをまとめます。スキルの基本は、スキル名のフォルダーと、その中の `SKILL.md` Markdown ファイルです。Markdown には、スキルの名前と説明、概要、呼び出すタイミングのガイダンスを定義するフロントマターがあります。フォルダーには、スクリプトやスキルが使用するリソースを格納するサブフォルダーを含めることもできます。

> [!NOTE]
> スキルに追加フォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` スキルは、プロジェクトの既存コマンドを使用するため、`SKILL.md` だけで構成されています。

スキルはプロジェクトの `.github/skills` フォルダーに配置してチームで共有するか、ユーザーのスキルフォルダー `~/.copilot/skills` に配置できます。

## スキルを確認する

Tailspin Toys チームが単体テスト、lint、型チェックを実行するために作成した `quality-checks` スキルを確認します。

1. Codespace に戻り、Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭の `name` と `description` を確認します。`description` は、スキルを呼び出すタイミングを Copilot に伝えます。
3. 指示を読み、テストと lint の手順をどのように案内するか確認します。
4. スキルにはまだ **Results output formatting** セクションがないことを確認します。

## 変更前にスキルを実行する

スキルは Copilot CLIから直接呼び出すか、自然言語で呼び出せます。Copilot にスキルの 3 つのチェックを実行させます。

1. フィルター会話を Interactive モードに戻します。
2. 次のプロンプトを使用します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

実行した内容、成功または失敗、ツールが実際に報告した情報を示す、読みやすいレポートを作成します。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新したスキルを実行する

変更を加えたので、動作を確認します。Copilot CLI は会話を再起動せずに編集済みスキルを再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 変更前と同じプロンプトを使用します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存のエージェントスキルをカスタマイズして使用しました。このレッスンでは、次を行いました。

- 単体テスト、lint、型チェック用の `quality-checks` スキルを確認した。
- 結果の形式をカスタマイズした。
- スキルを再読み込みして実行した。

この変更はフィルター機能とともに機能 PR に含めます。次は、[Playwright MCP サーバー経由][next-lesson]で Copilot にサイトを直接操作させます。

## その他のスキル例

次は追加タスクではなく、コミュニティの参考例です。

- [Agent Skills specification][skill-spec]
- [コントリビューションワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図とバンドルされたエクスポートスクリプト: `drawio`][drawio-example]
- [ブラウザーテスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
