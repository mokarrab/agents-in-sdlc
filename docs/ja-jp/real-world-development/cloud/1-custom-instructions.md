---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときはコンテキストが重要です。タスクを特定の方法で行う必要がある場合や、Copilot に伝えるべき背景情報がある場合は、そのコンテキストを利用可能な状態にします。[instruction ファイル][instruction-files]は、Copilot が何を行うかだけでなく、どのように行うかを理解するための案内です。

この演習では、次を行います。

- プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント規約が、リポジトリのカスタム指示とパススコープ指示ファイルを通して Copilot に届く仕組みを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい規約を追加します。

> [!NOTE]
> VS Code と CLI のコースと異なり、この演習では変更前後のプロンプト比較は行いません。Copilot cloud agent は GitHub Issue で非同期に作業するため、リアルタイムの並行比較は難しいためです。このコースでは後に cloud agent が作成したプルリクエストをレビューすることで、instruction ファイルの影響を確認します。

## Instruction ファイル

### シナリオ

優れた開発チームには、開発プラクティスのガイドラインと要件があります。Tailspin Toys のガイドラインには、次があります。

- データ層では常に単体テストが必要。
- UI はダークモードでモダンな外観にする。
- TSDoc ドキュメントコメントとしてコードにドキュメントを追加する。
- 各ファイルの先頭に、ファイルが行う処理を説明するコメントブロックを追加する。

instruction ファイルを使うことで、Copilot がチームの実践に沿ってタスクを実行できる情報を得られるようになります。

### カスタム指示

カスタム指示を使うと、コーディングスタイルや要件を Copilot に伝えられます。提案やコードスニペットをより適切に調整できる強力な機能です。コーディング規約、ライブラリ、好みのコメント形式を指定できます。リポジトリ全体の指示や、特定ファイル用のタスクレベル指示を作成できます。

instruction ファイルには主に 2 種類があります。

- リポジトリ内のすべてのリクエストに送られる、単一の `.github/copilot-instructions.md`。プロジェクトレベルの情報、Chat または CLI リクエストの大半に関係するコンテキスト、技術スタック、構築内容、ベストプラクティス、グローバルガイダンスを記述します。
- 特定のタスクやファイル種類向けの `.github/instructions/*.instructions.md`。TypeScript や Astro などの言語、UIコンポーネントの作成、単体テストセットの作成などに使います。

> [!NOTE]
> IDEで作業する場合、instruction ファイルは Copilot Chat のコード生成にのみ使用されます。コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの指示と `applyTo` フロントマターを持つ `*.instructions.md` ファイルの両方を使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、[その他の標準を使う instruction ファイル][custom-instructions-support]もサポートしています。

### instruction ファイル管理のベストプラクティス

instruction ファイルの作成について詳しく説明することはワークショップの範囲外です。ただし、サンプルプロジェクトの例は代表的なアプローチを示しています。

- `.github/copilot-instructions.md`には、構築内容、プロジェクト構造、グローバルコーディング規約など、プロジェクトレベルの案内を記述します。
- `*.instructions.md`には、単体テスト、Astroコンポーネント、データ層などのファイル種類や特定タスク向けの指示を記述します。
- 自然言語を使用します。案内を明確にし、コードの期待例と避けるべき例を示します。

instruction ファイルの作成方法や AI の使い方は唯一ではありません。実験を通して、プロジェクトに最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトで、堅牢な instruction ファイルのセットを用意することをお勧めします。このプロジェクトを確認すると、[UI更新][ui-instructions]や [Astro][astro-instructions]など多数のタスク向けファイルがあります。
>
> Copilot に instruction ファイルの生成も依頼できます。インターフェイスごとに操作は異なります (VS Codeの **Configure Chat → Generate Agent Instructions**、Copilot CLIの `/init`)。該当するコースで案内します。
>
> テンプレートや開始点を探す場合は、instruction ファイル、カスタムエージェント、その他のリソースが揃った [awesome-copilot][awesome-copilot]を参照してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム指示ファイルを確認する

リポジトリに含まれる instruction ファイルを確認します。コアの `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UIで開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** では、ネストされた **GitHub Actions Workflows** ガイダンスに注目します。これらは Copilot と行うすべての操作に適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzleデータ層、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドに注目してください。この glob (リポジトリルートからの相対パターン) が指示の適用対象ファイルを決定します。この例では、`**/*.test.ts` に一致する TypeScript テストファイルに適用されます。
5. プロジェクトの単体テスト作成に固有の指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの他の instruction ファイルや、プロジェクト内の既存ファイルへのリンクに注目します。これにより大きな instruction セットを再利用可能な小さなファイルに分割し、Copilot がコード生成時に参照する例を指定できます。(そこではリポジトリルートではなく instruction ファイルからの相対パスを使用します。)

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング規約が記述されていますが、コード内ドキュメントはまだ必須になっていません。次の手順では、TSDoc ドキュメントコメントとファイルコメントヘッダーのルールを追加します。

## 新しいリポジトリ規約を追加する

次に、ドキュメントを TSDoc ドキュメントコメントとファイルレベルのコメントヘッダーとしてコード内に記述する、プロジェクト全体のルールを追加します。後の演習で割り当てる Issue を cloud agent が処理するときに、このルールが適用されます。

編集前に作業ブランチを作成します (cloud agent は Issue の対象ブランチから指示を読みますが、編集は明確にコミットします)。

1. Codespace ターミナルから、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のとおり、`.github/copilot-instructions.md`はプロジェクトレベルの情報を Copilot に提供します。リポジトリのコーディング規約を文書化し、より適切なコード提案を得られるようにします。

1. `.github/copilot-instructions.md` を再度開きます。
2. 通常は 27 行付近にある **Code formatting requirements** セクションを探します。ここにはプロジェクトのコーディング規約が記述されていますが、コード内ドキュメントのルールがないため、生成されたヘルパーにドキュメントコメントがありません。
3. 既存の規約のすぐ下に、ファイルコメントヘッダーと TSDoc ドキュメントコメントを追加するよう Copilot に指示する次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したとおり、グローバルガイダンスにはリポジトリレベルの (`.github/copilot-instructions.md`) 指示、特定の言語・ファイル種類・タスクには `*.instructions.md` ファイルを使用できます。今回追加したドキュメントコメント規約のようなプロジェクト全体の規約には、リポジトリレベルのファイルが適しています。

## instruction の更新をコミット、プッシュ、マージする

Cloud agent は Issue が対象とするブランチから instruction ファイルを読みます。次の演習で Issue を Copilot に割り当てると、Copilot は `main` からブランチを作成するため、instruction の変更を `main` に反映する必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。cloud agent は次の演習で割り当てられた Issue を処理するときに、この指示を読みます。

> [!TIP]
> このワークショップでは `main`で直接作業することもできます。その場合はブランチを省略し、変更を直接 `main` にコミットできます。ブランチ手順は、実際のプロジェクトで行う方法に合わせています。

## まとめと次のステップ

このプロジェクトで Copilot が instruction ファイルからコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい規約を追加しました。このワークショップの残りで cloud agent が生成するプルリクエストに、追加した規約が反映されます。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot カスタマイズ用の instruction ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction ファイルのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
