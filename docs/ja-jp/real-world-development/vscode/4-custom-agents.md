---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクや領域に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルでエージェントを定義すると、Copilot に特定の作業を効果的に実行させるための指示、ベストプラクティス、コーディングパターン、ドメイン知識を与えられます。チームは専門知識を再利用可能なエージェントとしてコード化できます。[WCAG][wcag]準拠を強制するアクセシビリティエージェント、安全なコーディングプラクティスに従うセキュリティエージェント、一貫したテストパターンを維持するテストエージェントです。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダーまたはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を持つ YAML フロントマターを記述し、その後にエージェントの動作、専門知識、指示を定義する Markdown プロンプトを記述します。

### カスタムエージェントとエージェントスキルの比較

カスタムエージェントと[エージェントスキル][agent-skills-concept]には論理的な重複があります。どちらも主に Markdown ファイルで定義し、AI に操作方法を伝えます。分離する方法は、**カスタムエージェント**を作業者、**スキル**をツールと考えることです。

カスタムエージェントは独自のコンテキストウィンドウを持ち、スキルや他のエージェントを調整して作業を行います。このラボでは、アクセシビリティカスタムエージェントがサイトをアクセシビリティガイドラインに照らしてレビュー・更新します。その過程で、PRワークフローのスキルやテストを実行・管理するスキルを呼び出す場合があります。

> [!NOTE]
> カスタムエージェントの作成方法に唯一の正解はありません。AI の使い方と同様に、テストと反復を通して環境やシナリオに合う方法を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚的な能力や好みにかかわらず、すべてのユーザーがクラウドファンディングプラットフォームにアクセスできるよう取り組んでいます。ユーザーからのフィードバックでは、テキストと背景のコントラスト不足により、現在のダークテーマを読みにくいと感じる人がいることが分かりました。このアクセシビリティ問題に対処するため、デザインチームはオン・オフを切り替えられる高コントラストモードの実装を依頼しました。

アクセシビリティは重要なため、できるだけ迅速に実装する必要があります。カスタムエージェントを使って機能を生成します。

この演習では、次を行います。

- 既存のアクセシビリティカスタムエージェントを確認します。
- Copilot Chatのアクセシビリティエージェントを使って高コントラストモードを実装します。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに作成されています。内容を確認し、Copilot をどのように案内するか理解します。

Codespaceに戻り、ターミナルを開いて、アクセシビリティ作業用の新しいブランチを `main` から作成します (演習 3のフィルター PRとは分けます)。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML フロントマターを確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` を含むフロントマターが必須です。

3. 続くセクションを確認します。
   - アクセシブルなウェブサイトのコード生成時に守るコア責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と間違い。

## Copilot Chatでカスタムエージェントを使用する

VS Codeは `.github/agents`で定義されたすべてのカスタムエージェントを Copilot Chat ビュー下部のエージェントドロップダウンに表示します。カスタムエージェントを選択すると、チャットセッションをそのエージェントの指示とツールにスコープできます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespaceに戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なるため、必要な箇所で案内します。

1. まだ選択していない場合は、Chat ビューのエージェントドロップダウンから **Agent** を選択します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. チャットビュー下部のエージェントドロップダウンを選択します (アクティブエージェントが表示され、既定では **default** です)。
3. 利用可能なエージェント一覧から **Accessibility agent** を選択します。
4. アクセシビリティエージェントに次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat が作業を開始し、コードベースを調査し、変更案を提示し、プロジェクトファイルを編集します。各編集はファイルパスと差分とともにチャット内にインライン表示されます。
6. 編集が反映されると、**Files changed** インジケーターが更新され、エージェントが変更した作業セットを確認できます。

> [!NOTE]
> この処理には数分かかる場合があります。Copilot はリポジトリに実際の変更を加えます。作業中に Astroコンポーネント、CSS、関連テストなどの既存ファイルを編集します。

次の演習で、この進行中の作業をレビューして方向付けします。

## まとめと次のステップ

このレッスンでは、特定のタスクや領域に合わせた専門 AI アシスタントである GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントを使うと、チームの専門知識と規約を再利用可能なエージェントにコード化し、Copilot が特定の作業を効果的に実行できるようになります。

確認した概念は次のとおりです。

- カスタムエージェントの定義方法。
- Copilot Chatのエージェントモードでカスタムエージェントを使用する方法。

次は、変更をレビューし、同じセッションにライトモード切り替えを追加するため、[エージェントの作業を監視・方向付け][next-lesson]します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDEでカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Codeのカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの設定][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
