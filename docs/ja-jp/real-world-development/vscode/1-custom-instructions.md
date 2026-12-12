---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときはコンテキストが重要です。タスクを特定の方法で行う必要がある場合や、Copilot に伝えるべき背景情報がある場合は、そのコンテキストを利用可能な状態にします。Copilot とコンテキストを共有する方法は複数あります。特に重要なのは、コード生成の案内を提供する[instruction ファイル][instruction-files]です。

この演習では、次を行います。

- プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント規約が、リポジトリのカスタム指示とパススコープ instruction ファイルを通して Copilot に届く仕組みを確認します。
- 現在の指示を使用して、フィルター用の最初のデータセット (発行元ヘルパー) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい規約を追加します。
- 同じプロンプトを再実行し、生成コードが新しい規約を採用する様子を確認します。
- instruction の更新とフィルター用データを `main` にコミットし、次の演習で更新されたガイダンスを Copilot が使用できるようにします。

> [!CAUTION]
> 生成コードは設定した規約と異なる場合があります。Copilot は確率的に動作します。この演習の目的は、instruction 更新後の動作傾向を確認することであり、出力を文字単位で一致させることではありません。

## Instruction ファイル

### シナリオ

優れた開発チームには、開発プラクティスのガイドラインと要件があります。Tailspin Toys のガイドラインには、次があります。

- データ層では常に単体テストが必要。
- UI はダークモードでモダンな外観にする。
- TSDoc ドキュメントコメントとしてコードにドキュメントを追加する。
- 各ファイルの先頭に、ファイルが行う処理を説明するコメントブロックを追加する。

instruction ファイルを使うことで、Copilot がチームの実践に沿ってタスクを実行できる情報を得られます。

### カスタム指示

カスタム指示を使うと、コーディングスタイルや要件を Copilot に伝えられます。提案やコードスニペットをより適切に調整できる強力な機能です。コーディング規約、ライブラリ、好みのコメント形式を指定できます。リポジトリ全体の指示や、特定ファイル用のタスクレベル指示を作成できます。

instruction ファイルには主に 2 種類あります。

- リポジトリ内のすべてのリクエストに送られる、単一の `.github/copilot-instructions.md`。プロジェクトレベルの情報、Chat または CLI リクエストの大半に関係するコンテキスト、技術スタック、構築内容、ベストプラクティス、グローバルガイダンスを記述します。
- 特定のタスクやファイル種類向けの `.github/instructions/*.instructions.md`。TypeScript や Astro などの言語、UI コンポーネントの作成、単体テストセットの作成などに使います。

> [!NOTE]
> IDEで作業する場合、instruction ファイルは Copilot Chat のコード生成にのみ使用されます。コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの指示と `applyTo` フロントマターを持つ `*.instructions.md` ファイルの両方を使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、[その他の標準を使う instruction ファイル][custom-instructions-support]もサポートしています。

### instruction ファイル管理のベストプラクティス

instruction ファイルの作成について詳しく説明することはワークショップの範囲外です。ただし、サンプルプロジェクトの例は代表的なアプローチを示しています。

- `.github/copilot-instructions.md`には、構築内容、プロジェクト構造、グローバルコーディング規約など、プロジェクトレベルの案内を記述します。
- `*.instructions.md`には、単体テスト、Astro コンポーネント、データ層などのファイル種類や特定タスク向けの指示を記述します。
- 自然言語を使用します。案内を明確にし、コードの期待例と避けるべき例を示します。

instruction ファイルの作成方法や AI の使い方は唯一ではありません。実験を通して、プロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトで、堅牢な instruction ファイルのセットを用意することをお勧めします。このプロジェクトを確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions]など多数のタスク向けファイルがあります。
>
> Copilot に instruction ファイルの生成も依頼できます。インターフェイスごとに操作は異なります (VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLIの `/init`)。該当するコースで案内します。
>
> テンプレートや開始点を探す場合は、instruction ファイル、カスタムエージェント、その他のリソースが揃った [awesome-copilot][awesome-copilot]を参照してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム指示ファイルを確認する

リポジトリに含まれる instruction ファイルを確認します。コアの `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UIで開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards**ではネストされた **GitHub Actions Workflows** ガイダンスに注目します。これらは Copilot と行うすべての操作に適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ層、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドに注目してください。この glob (リポジトリルートからの相対パターン) が指示の適用対象ファイルを決定します。この例では、`**/*.test.ts` に一致する TypeScript テストファイルに適用されます。
5. プロジェクトの単体テスト作成に固有の指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの他の instruction ファイルや、プロジェクト内の既存ファイルへのリンクに注目します。これにより大きな instruction セットを再利用可能な小さなファイルに分割し、Copilot がコード生成時に参照する例を指定できます。(パスは instruction ファイルからの相対パスです。)

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング規約がありますが、コード内ドキュメントはまだ必須になっていません。次の手順では、TSDoc ドキュメントコメントとファイルコメントヘッダーのルールを追加します。

## 変更用ブランチを作成する

ベストプラクティスに沿って、変更用ブランチを作成します。

1. 前の演習から Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction 更新前に Copilot Chat を使用する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespaceに戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なるため、必要な箇所で案内します。

カスタム指示の影響を見るため、まず現在の instruction ファイルを使用してプロンプトを送信します。その後更新し、同じプロンプトを再送信して違いを確認します。

1. 前の演習で開いていたエディタータブを閉じ、Copilot に必要なコンテキストだけを与えます。
2. `src/lib/publishers.ts` を開き、Copilot にヘルパーの配置場所を伝えます。
3. Chat ビューのエージェントドロップダウンから **Agent** を選択します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調査し、ヘルパーファイルとテストを含むコード更新を適用します。
6. 提案されたヘルパーは、最初の引数として `db` クライアントを受け取り、発行元オブジェクトの型付き配列を返す型付き関数です。これは `.github/instructions/drizzle.instructions.md` ( `src/lib/*.ts` に適用) のデータ層規約に基づきます。
7. 提案されたコードに TSDoc ドキュメントコメントとファイルレベルのコメントヘッダーがないことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもドキュメントコメントを追加する場合があります。その場合でも問題ありません。instruction 更新後の一貫性の改善がポイントです。

## 新しいリポジトリ規約を追加する

前述のとおり、`.github/copilot-instructions.md`はプロジェクトレベルの情報を Copilot に提供します。リポジトリのコーディング規約を文書化し、より適切なコード提案を得られるようにします。

1. `.github/copilot-instructions.md` を再度開きます。
2. 通常は 27 行付近にある **Code formatting requirements** セクションを探します。ここにはプロジェクトのコーディング規約が記述されていますが、コード内ドキュメントのルールがないため、生成されたヘルパーにドキュメントコメントがありません。
3. 既存の規約のすぐ下に、ファイルコメントヘッダーと TSDoc ドキュメントコメントを追加する次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したとおり、グローバルガイダンスにはリポジトリレベルの (`.github/copilot-instructions.md`) 指示、特定の言語・ファイル種類・タスクには `*.instructions.md` ファイルを使用できます。今回追加したドキュメントコメント規約のようなプロジェクト全体の規約には、リポジトリレベルのファイルが適しています。

## プロンプトを再実行して変更を確認する

1. Copilot Chat に戻り、**New Chat** を選択してバッファをクリアします。
2. `src/lib/publishers.ts` を再度開き、Copilot の対象を正しいファイルにします。
3. 前と同じプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルは次のようなコメントブロックで始まります。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数には次のような TSDoc コメントが含まれます。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot に新しいプロジェクト規約を適用させ、次の演習で利用する実際のコードに反映できました。

## instruction とプッシュブランチをコミットする

instruction ファイルはリポジトリのその他のアセットと同様にソース管理します。ブランチをコミットしてリポジトリにプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルウィンドウを開きます。
2. ターミナルで次を実行し、instruction 更新とヘルパーの変更が存在することを確認します。

   ```bash
   git status
   ```

3. instruction 更新とヘルパー基盤で Copilot が変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加のサポート更新 (テストなど) が表示された場合は、そのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログのドキュメント規約 Issue に関連付けたプルリクエストを作成します。手動でも作成できますが、プロジェクトに接続済みの GitHubツールを使って Copilot に依頼できます。Copilot に Issue を検索させ、PR を作成させ、マージさせます。

> [!NOTE]
> これは GitHub 上で Copilot が操作を行う最初の演習です。プロジェクトテンプレートに GitHubツールが接続済みなのでセットアップは不要です。最初にツールを使用するとき、VS Code から GitHubへのサインインを求められる場合があります。表示される手順に従って許可してください。この接続の仕組み (Model Context Protocol) は後の演習で学びます。

1. Codespace内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat を開き、エージェントピッカーで **Agent** を選択します。
3. instruction ファイル更新に関連する Issue を検索し、現在のブランチから instruction 更新と発行元ヘルパー基盤を説明する PR を作成するよう依頼します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue の検索と PR 作成を開始します。
5. Copilot が GitHub 操作を代行できるよう求められたら、コマンドを確認し、必要に応じて **Allow** を選択します。
6. PR 作成後、PR のマージとローカルブランチの main への復帰を依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作とシェルコマンドの実行を Copilot に許可するプロンプトが表示されたら、コマンドを確認し、必要に応じて **Allow** を選択します。

GitHub Copilot の支援でプルリクエストを作成してマージできました。

## まとめと次のステップ

このプロジェクトで Copilot が instruction ファイルからコンテキストを取得する仕組みを確認し、VS Codeの Copilot Chat を使って次を行いました。

- 現在の instruction を使ったコード生成プロンプトを送信し、Copilot の出力を確認した。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい規約を追加した。
- 同じプロンプトを再実行し、提案コードが新しい規約を採用する様子を確認した。
- instruction 更新とヘルパー基盤を `main` にコミットし、次の演習の土台にした。

次は、[エージェントモード][next-lesson]で instruction を使い、Copilot にコードベース全体の新機能を追加させます。

## リソース

- [GitHub Copilot カスタマイズ用の instruction ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人カスタム指示][personal-instructions]
- [Awesome Copilot — instruction ファイルのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
