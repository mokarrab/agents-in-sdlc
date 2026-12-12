---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルター機能を構築しました。プルリクエストを作成する前に、ブラウザーで実際に動作することを確認します。アプリを手動で操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実ブラウザーで機能をテストさせます。その後、ブランチを公開して PR を作成します。

この演習では、次を行います。

- Model Context Protocol (MCP) と MCP サーバーが Copilot に新しいツールを提供する仕組みを理解します。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot にブラウザーでフィルター機能を手動テストさせます。
- ブランチを公開し、フィルター機能のプルリクエストを作成します。

## Model Context Protocol (MCP)とは

エージェントモードはエディターの範囲を超えて外部リソースにアクセスできると、さらに強力になります。Model Context Protocol (MCP)は、Copilot が外部ツールやサービスに接続する標準的な方法です。

![エージェントモードの内部動作と、コンテキスト、LLM、MCPサーバーや VS Code拡張機能が提供するツールとの対話を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)は、AI エージェントが外部ツールやサービスと通信する方法を提供します。MCP を使うと、AI エージェントは外部ツールやサービスとリアルタイムで通信できます。リソースを使って最新情報にアクセスし、ツールを使って代わりに操作を実行できます。

これらのツールとリソースには MCP サーバー経由でアクセスします。MCP サーバーは AI エージェントと外部ツール・サービスの橋渡しです。既存 API や NPMパッケージなどのローカルツールとの通信を管理します。各 MCP サーバーは、AI エージェントが利用できるツールとリソースのセットを提供します。

代表的な MCP サーバーには次があります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHubリポジトリを管理する API にアクセスできます。リポジトリ作成、更新、Issueやプルリクエスト管理などをエージェントに実行させられます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を提供します。ウェブページへの移動、フォーム入力、ボタン選択などをエージェントに実行させられます。

さまざまなツールやリソースにアクセスできる MCP サーバーは多数あります。GitHub はエコシステムの発見と貢献を促進する[MCP registry](https://github.com/mcp)を運営しています。

> [!CAUTION]
> MCP サーバーはプロジェクトの他の依存関係と同様に扱ってください。使用前にソースコードを確認し、公開元を検証し、セキュリティへの影響を検討してください。信頼できる MCP サーバーだけを使用し、機密リソースや操作へのアクセス許可には注意してください。

## MCP 設定を確認する

`.vscode/mcp.json` は、この VS Codeワークスペースで利用可能な MCP サーバーを設定します。

1. Codespaceで `.vscode/mcp.json` を開きます。
2. `github` サーバーがすでに設定されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この `github` エントリはプロジェクトテンプレートに含まれるため、前の演習で Copilot がバックログを読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使用するためローカルにインストールする必要はありません。VS Code が HTTP で接続し、Copilot がツールを初めて使用する際に GitHubで認証します。

## Playwright MCP サーバーを追加する

2 件目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]を使うと Copilot が制御できるブラウザーを利用できます。機能テストに必要です。

1. `.vscode/mcp.json` の `github` に加えて `playwright` エントリを追加し、次の形にします。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

リモートの `github` サーバーと異なり、`playwright` は**ローカル**サーバーです。VS Code が `npx @playwright/mcp@latest` を実行してマシン上で起動します。`--headless` フラグはブラウザーを表示ウィンドウなしで実行します。Codespaceではデスクトップ画面がないため、この設定が必要です。

> [!NOTE]
> Tailspin Toys プロジェクトはエンドツーエンドテストですでに Playwright を使用しているため、必要なブラウザーは通常インストール済みです。Copilot がブラウザー不足を報告した場合は、`npx playwright install chromium` を実行させて再試行します。

## サーバーを起動して信頼する

VS Codeは MCP サーバーを**必要時**に起動します。Copilot がサーバーのツールを初めて使用する際、VS Code が起動して信頼確認を求めます。

1. `.vscode/mcp.json` の `playwright` エントリ上部に **Start** 操作が表示されます。選択してサーバーを起動し、設定が正しいことを確認します。
2. VS Codeがサーバーへの信頼確認を求めたら、設定を確認して信頼を選択します。

手動起動は任意です。省略した場合は、次の手順で Copilot がツールを初めて使用するときに VS Code がサーバーを起動し、信頼確認を求めます。

## フィルター機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot が実ブラウザーを操作できます。ユーザーがアプリを操作して確認する代わりに、エージェントがページを開き、フィルターを適用し、結果を報告します。会話を離れずに機能が期待どおり動作することを確認できます。

Playwright MCP サーバーは内部でスクリーンショットではなく、ページの[アクセシビリティツリー][playwright-mcp-server]を利用します。ボタン、リンク、リスト項目などの構造化されたラベル付き要素を支援技術と同じ方法で処理するため、機能確認を簡易アクセシビリティ確認にも利用できます。

サーバーを接続しアプリを実行したら、Copilot にフィルター機能の確認を依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各ステップを実行し、結果を報告します。Issue の受入基準と照らして要約を確認します。問題がある場合はフォローアップ質問を送るか、プルリクエスト作成前にコード修正を依頼します。

> [!NOTE]
> このテストではアプリが `http://localhost:4321`で実行されている必要があります。開発サーバーを停止した場合は、プロンプト送信前に再起動します。Copilot が Playwright MCP サーバーを初めて使用するとき、ブラウザーのダウンロードが必要な場合があります。ブラウザー不足が報告されたら、`npx playwright install chromium` を実行させて再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認できたので、チームがレビューできるようプルリクエスト (PR) を作成します。最初に `filtering-vscode` ブランチを公開します。

1. Codespaceの **Source Control** パネルに移動し、Copilot が変更した内容を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンでコミットメッセージを生成します。

   ![変更内容を示す Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プルリクエストを作成する

PR は github.com または GitHub CLIなど複数の方法で作成できます。すでに GitHub Copilot を使用しているため、Copilot に作成を任せます。関連 Issue を検索し、Issue に関連付けて PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. エージェントドロップダウンで **Agent** を選択し、Copilot が GitHubツールを使用できるようにします。
3. Copilot に PR 作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、Copilot に情報収集と操作の実行を許可します。初めて GitHubツールを使用するときは GitHub認証を求められる場合があります。表示される手順に従ってください。
5. Copilot が Issue を検索し、正しい Issue を見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択してプルリクエストを確認しますが、**まだマージしないでください**。

## まとめと次のステップ

この演習では、次を行いました。

- Model Context Protocol (MCP) と MCP サーバーが Copilot に新しいツールを提供する仕組みを理解した。
- Playwright MCP サーバーをワークスペースに追加した。
- 提供前にブラウザーでフィルター機能を手動テストした。
- ブランチを公開し、フィルター機能のプルリクエストを作成した。

MCP サーバーを使って機能を**テスト**しましたが、MCP は Copilot を拡張する方法の一つです。次は、アクセシビリティレビューなどの集中タスクを効率化するために、[カスタムエージェントを作成][next-lesson]します。

## リソース

- [MCPとは、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Codeの MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
