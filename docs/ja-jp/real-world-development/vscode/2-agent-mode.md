---
title: "演習 2 - Copilot エージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの単純な更新でも、複数ファイルの更新やテスト実行などの操作が必要になることが一般的です。開発者の流れでは、必要なファイルを探し、変更し、テストを実行し、デバッグし、見落としたファイルを特定し、再度更新する必要があります。

ここで Copilot エージェントモードが役立ちます。

Copilot エージェントモードは、IDE内でより自律的に動作します。開発者に似た動作をし、既存のプロジェクト構造を調査し、必要な更新を行い、テストなどのタスクを実行し、発見した問題を自動修正します。エージェントモードを使ってサイトに新機能を追加する方法を確認します。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる体験向けに設計されています。エージェントモードは IDE内でタスクを実行し、迅速なフィードバックと対話を可能にします。cloud agent はチームメンバーとして非同期に作業し、Issue とプルリクエストで対話するペアプログラマーとして設計されています。

この演習では、次を学びます。

- Copilot エージェントモードがプロジェクトを調査し、関連ファイルを特定し、連携した変更を行う方法。
- GitHub Copilot エージェントモードが UI とデータ層全体に新機能を実装する方法。
- マージ前に Copilot エージェントモードが生成した変更とテストをレビューする方法。

## シナリオ

ゲーム数が増えるため、ユーザーがカテゴリーと発行元でフィルターできるようにします。前の演習で発行元ヘルパーを追加したため、Copilot エージェントモードで残りのデータ層、UI、テスト作業を完了します。

## Tailspin Toys ウェブサイトを実行する

変更前に、Tailspin Toys ウェブサイトを確認し、現在の機能を理解します。

ウェブサイトは開発者テーマのボードゲーム向けクラウドファンディングプラットフォームです。ゲーム一覧と詳細を表示します。単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。ページは Drizzle ORM を通してフロントマター内でローカル SQLite データベースを直接照会します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、標準 DOM API を使用する小さくスコープされた Astro `<script>`で対話性を追加します。

### ウェブサイトを起動する

ウェブサイトの実行を簡単にするため、単一の Astro 開発サーバーを起動する `npm run dev` タスクがあります。GitHub Codespaceで次の手順を実行します。

1. Codespace に戻ります。前の演習後は `main` にいるはずです。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して Codespace 内に新しいターミナルウィンドウを開きます。
3. フィルター作業用の新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドでウェブサイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次に似たURLを示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321`をブラウザーで開くダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルの Astro サーバーアドレス `http://localhost:4321` を選択してウェブサイトを開きます。

> [!NOTE]
> Codespaceを使用している場合、ターミナルから localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的にリダイレクトされます。これは Codespaceへのプライベートトンネルです。

### ウェブサイトを確認する

ウェブサイトの実行中は機能を確認できます。主な機能は次です。

- **Home Page**: タイトル、画像、説明付きのボードゲーム一覧を表示します。
- **Game Details Page**: ゲームを選択すると、タイトル、説明、発行元、カテゴリーなどの詳細を表示します。

## Copilotでバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespaceに戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なるため、必要な箇所で案内します。

ウェブサイトの初期実装は動作していますが、新機能を追加して拡張します。まずバックログを確認します。テンプレートからプロジェクトをセットアップすると、Issue のバックログが自動作成されます。GitHub Copilot に一覧を表示させましょう。

1. Chat ビューのエージェントドロップダウンから **Agent** を選択します。**Agent** はファイル間の変更を自律的に計画・実装し、ターミナルコマンドを実行し、ツールを呼び出します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップ作成者は特定のモデルを推奨しているわけではありません。このワークショップでは Claude Sonnet 4.5 を使用したため、手順に含めています。提案されるコードが比較的一貫し、良好な体験が得られることを期待しています。ただし、LLM は確率的なため、提案が手順と異なる場合があります。これは正常で想定される動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP コマンドを使用する場合がありますが、タスクを完了できるはずです。

3. 次のプロンプトを Copilot に送信し、GitHub リポジトリのバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して Issue 一覧を表示するコマンドを実行します。
5. 生成された Issue 一覧を確認します。

Copilot はユーザーにとって有用度が高い項目を基準に、Issue の優先順位付けまで行います。

## instruction ファイルを確認する

エージェントにコード生成を開始させる前に、Copilot に作業コンテキストを与える instruction ファイルを確認します。[ユーザーインターフェイス (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) ファイルを利用します。このファイルには、ウェブサイトへの機能追加の方法に関するコンテキストがあります。

1. Codespaceで `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加の全体的なガイダンスを確認します。次を含みます。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト容易性、アクセシビリティの原則。
   - Astro、Tailwind CSS、Drizzle など、各ファイル種類向け instruction ファイルへのリンク。

> [!TIP]
> instruction ファイルでは、他の instruction ファイルやプロジェクト内ファイルを参照できます。パスは instruction ファイルの場所からの相対パスです。これにより再利用、複雑な指示の分割、例やテンプレートの提供ができます。

## フィルター機能を実装する

フィルター機能を完了するには、アプリケーションに少なくとも 3 種類の更新が必要です。

- データ層 (`src/lib/`) のフィルター処理を追加または改善する。
- フィルター動作のテストを追加または更新する。
- ゲーム一覧ページを更新してフィルター UI を追加する。

また、マージ前にテストを実行してすべて通過させる必要があります。Copilot エージェントモードでこれらのタスクを実行します。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions** を選択し、instruction ファイルとして **ui** を選択します。

   ![UI instruction ファイルの選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトを Copilot に送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトの調査から開始し、目的の機能に関連するファイルを特定します。データ層ヘルパー、UI、テストを確認し、ファイル変更とテスト実行を開始します。

   ![Copilot がプロジェクトファイルを調査するスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクト調査、ファイル変更、テスト実行などを行います。タスクとコードベースの複雑さによって数分かかる場合があります。作業中にエディターに **Keep** と **Undo** ボタンが表示される場合があります。完了時にはすべての変更について **Keep** または **Undo** を選択できるため、作業中は選択する必要はありません。

7. Copilot の指示に従い、**Continue** を選択してテストを実行します。

   ![テスト実行を確認する Copilot Chat ペインのダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中にテストが失敗する場合があります。問題ありません。Copilot はコード生成とテストを反復し、エラーがなくなるまで完了します。

   ![Copilot エージェントモードの完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 潜在的な問題がないか生成コードを確認します。

> [!CAUTION]
> Copilot などの AIツールが生成したコードは、必ずレビューしてください。

10. ウェブサイトを実行中のブラウザーに戻り、新機能を確認します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot エージェントモードを使って Tailspin Toys ウェブサイトに新機能を追加する方法を確認しました。次を学びました。

- Copilot エージェントモードが UI とデータ層全体に新機能を実装する方法。
- Copilot エージェントモードがプロジェクトを調査し、関連ファイルを特定し、連携した変更を行う方法。
- コードベースへマージする前に、Copilot エージェントモードが生成した変更とテストをレビューする方法。

次は、[Playwright MCP サーバーで機能をテスト][next-lesson]し、プルリクエストを作成します。

### ボーナス演習 — ページネーションを実装する

ゲーム数が増えるため、ページネーションが必要になります。この演習で学んだスキルを使い、Copilot にサイトのページネーション実装を依頼します。

- 既存の instruction ファイルを使用するなど、既存のベストプラクティスに従います。
- ページサイズをユーザーが選択できるか固定するかを決めます。
- プロンプトに実装に必要な案内を含めます。
- GitHub Copilot からの変更依頼やコンテキスト提供を通して反復が必要になる場合があります。これは Copilot を使う通常の流れです。

## リソース

- [Copilot の Ask、Edit、Agent モード: 用途と使い分け][choose-mode]
- [VS Codeのエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
