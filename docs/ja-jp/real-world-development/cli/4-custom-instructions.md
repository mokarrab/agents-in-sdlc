---
title: "レッスン 4 - カスタム指示で Copilot を案内する"
description: "リポジトリの指示を確認し、ドキュメント規約を追加し、フィルターコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときはコンテキストが重要です。タスクを特定の方法で行う必要がある場合は、その案内を Copilot が利用できる形で提供します。[instruction ファイル][instruction-files]には、必要なコードだけでなく、コードの構造方法も記述します。フィルター機能を構築したところで、Copilot が使用した指示を確認し、ドキュメント規約を追加してコードに適用します。

このレッスンでは、次を行います。

- リポジトリの指示とパススコープ指示ファイルがエージェントに届く仕組みを確認します。
- 指示ファイルを更新し、コーディング規約が守られるようにします。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

優れた開発チームには、開発プラクティスのガイドラインと要件があります。Tailspin Toys のガイドラインには、次の項目があります。

- コメントはコードを繰り返すのではなく、意図や分かりにくい判断を説明する。
- `db/` と `src/lib/` のエクスポート関数は、目的、パラメーター、戻り値を TSDoc/JSDoc で文書化し、存在する場合は inject 可能な `db` 引数を含める。
- 再利用可能な Astro コンポーネントは `Props` の契約を文書化し、関連コードの変更時にはコメントを最新に保つ。
- 既存のフォーマットと lint のガイダンスを維持する。

instruction ファイルを使うことで、Copilot がチームの実践に沿った作業に必要な情報を得られるようにします。

## Instruction ファイル

カスタム指示を使うと、コーディングスタイルや要件を Copilot に伝えられます。提案やコードスニペットをより適切に調整できる強力な機能です。ライブラリ、コメントの好みなど、コーディング規約を指定できます。リポジトリ全体の指示や、特定ファイル用のタスクレベル指示を作成できます。

instruction ファイルには主に 2 種類があります。

- リポジトリ内のすべての Copilot リクエストに送られる、単一の `.github/copilot-instructions.md`。プロジェクト全体に関係する情報を記述します。
- 特定の言語、ファイル種類、タスク向けの `.github/instructions/*.instructions.md`。

> [!NOTE]
> その他の指示形式とサポート状況は環境によって異なります。特定の形式を使用する前に、[カスタム指示のサポートリファレンス][custom-instructions-support]を確認してください。

## プロジェクトのカスタム指示ファイルを確認する

スタータープロジェクトには、instruction ファイルが含まれています。変更による影響を確認するため、まず既存の内容を確認します。

1. Codespace に戻ります。
2. Codespaces エディター (ターミナルではありません) で `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングガイダンスを確認します。これらの指示は、このリポジトリでの Copilot のすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データ層、テストなどへの指示があります。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドに注目します。この glob が指示の適用対象ファイルを決定します。
6. `.github/instructions/drizzle.instructions.md` を開き、他の instruction ファイルや既存プロジェクトファイルへのリンクを確認します。大きな指示セットを再利用可能な小さなファイルに分割し、Copilot が従う例を指定できます。

## チームのガイダンスに合わせて指示ファイルを更新する

既存のファイルは有効ですが、まだ不足があります。新しく生成する TypeScript に TSDoc コメントを追加するため、コアの `copilot-instructions.md` を変更します。

1. `.github/copilot-instructions.md` にある **Code formatting guidance** セクションを探します。通常は 35 行付近です。
2. 次の内容を最後の箇条書きとして追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使用する

Copilot CLI は会話開始時にリポジトリの指示を読み込みます。指示を保存したら、フィルター機能のコンテキストを失わずに会話を終了して再開し、新しいガイダンスを適用させます。

1. フィルター会話が開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動保存します。
2. `game-filters-cli` ブランチのリポジトリルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたらフィルター会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新したガイダンスの適用を Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しく生成された TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction ファイルからコンテキストを取得する仕組みを確認し、新しい規約を機能に適用しました。具体的には、次を行いました。

- instruction ファイルからエージェントに届くコンテキストを確認した。
- 指示ファイルを更新し、コーディング規約を適用した。
- 指示ファイルがコードに与える影響を確認した。

次は、[再利用可能な quality-checks スキルをカスタマイズして実行][next-lesson]し、lint とテストを継続的に実行できるようにします。

## リソース

- [Copilot CLI 用カスタム指示を追加する][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Awesome Copilot — instruction ファイルのコレクション][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
