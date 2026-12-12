---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または設定し、ブラウザーでフィルター機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くだけでは機能を十分に検証できません。データや外部サービスを扱う必要があり、Copilot が利用できる追加の自動化も必要です。ここで MCP サーバーが役立ちます。MCP サーバーを使うと Copilot は CLI の組み込み機能を超え、追加のツールとサービスを利用できます。

このレッスンでは、次を行います。

- Model Context Protocol (MCP) と Copilot CLI の使用方法を理解します。
- 利用できない場合に Playwright MCP サーバーを追加します。
- エージェントにブラウザーを操作させ、フィルター機能を確認します。

## シナリオ

単体テストやエンドツーエンドテストも重要ですが、UI の更新を検証するには実際に操作する必要があります。Copilot が作業中のウェブサイトを利用者と同じように操作できるようにし、変更が期待どおりに動作するかをより多くの観点で確認します。

## Model Context Protocol (MCP)とは

[Model Context Protocol (MCP)][mcp-blog-post]は、AI エージェントが外部ツールやサービスと通信する方法を提供します。MCP を使うと、AI エージェントは外部ツールやサービスとリアルタイムで通信できます。そのため、最新情報にアクセスし、代わって操作を実行できます。

これらのツールとリソースには MCP サーバー経由でアクセスします。MCP サーバーは AI エージェントと外部ツール・サービスの橋渡しをします。各 MCP サーバーは、AI エージェントが利用できるツールとリソースのセットを提供します。

代表的な MCP サーバーには次があります。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、Issue、プルリクエストを管理する API へのアクセスを提供します。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化機能を提供します。

MCP サーバーは多数あります。GitHub はエコシステムの発見と貢献を促進する [MCP registry][mcp-registry]を運営しています。

> [!CAUTION]
> MCP サーバーはプロジェクトの他の依存関係と同様に扱ってください。使用前にソースコードを確認し、公開元を検証し、セキュリティへの影響を検討してください。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーがまだ利用できない場合は追加し、Copilot が利用者と同じようにウェブサイトを操作できるようにします。

> [!NOTE]
> Copilot CLI に Playwright MCP がすでに設定されている場合は、セットアップ手順を省略して次のセクションに進んでください。

1. Codespace に戻ります。
2. Copilot CLIで次のコマンドを入力し、MCP サーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` を入力し、<kbd>Tab</kbd> を押します。
4. サーバータイプが **STDIO** であることを <kbd>Enter</kbd> で確認し、<kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して、新しい MCP サーバーを保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを終了します。

## Playwright を使って Copilot に機能を確認させる

これまで機能が期待どおり動作することを手動で確認しました。ここでは、Copilot の Playwright MCP サーバーを使って同じ確認を行います。

1. 次のプロンプトを使い、Copilot に Playwright MCP サーバーで機能を検証させます。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> MCP サーバーの使用は Copilot が通常判断しますが、明示的に指定しても問題ありません。使用すべきツールを案内すると、より安定した結果を得やすく、トークンの節約にもなります。

2. Copilot がブラウザーで機能を確認する操作を表示する様子を確認します。
3. レポートを読み、すべて期待どおりに動作することを確認します。

Copilot がサーバーを起動し、Playwright でウェブサイトを操作し、サーバーを停止してレポートを提示します。

## まとめと次のステップ

Copilot CLI から Playwright MCP サーバーを使い、実際のブラウザーで機能を確認できました。振り返ると、次を行いました。

- Model Context Protocol (MCP) とその用途を理解した。
- 利用できない場合に Playwright MCP サーバーを追加した。
- エージェントにブラウザーを操作させ、フィルター機能を確認した。

次は、スキルとブラウザーツールを専門的な役割にまとめる [QA カスタムエージェントを作成][next-lesson]します。

## リソース

- [MCPとは、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
