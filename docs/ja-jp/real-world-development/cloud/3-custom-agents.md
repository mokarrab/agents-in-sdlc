---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクや領域に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルでエージェントを定義すると、Copilot に特定の作業を効果的に実行させるための指示、ベストプラクティス、コーディングパターン、ドメイン知識を与えられます。チームは専門知識を再利用可能なエージェントとしてコード化できます。たとえば、[WCAG][wcag]への準拠を強制するアクセシビリティエージェント、安全なコーディングプラクティスに従うセキュリティエージェント、一貫したテストパターンを維持するテストエージェントです。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダーまたはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を持つ YAML フロントマターを記述し、その後にエージェントの動作、専門知識、指示を定義する Markdown プロンプトを記述します。

### カスタムエージェントとエージェントスキルの比較

カスタムエージェントと[エージェントスキル][agent-skills-concept]には論理的な重複があります。どちらも主に Markdown ファイルで定義し、AI に操作方法を伝えます。分離する方法は、**カスタムエージェント**を作業者、**スキル**をツールと考えることです。

カスタムエージェントは独自のコンテキストウィンドウを持ち、スキルや他のエージェントを調整して作業を行います。このラボでは、アクセシビリティカスタムエージェントがサイトをアクセシビリティガイドラインに照らしてレビュー・更新します。その過程で、PRワークフローのスキルやテストを実行・管理するスキルを呼び出す場合があります。

> [!NOTE]
> カスタムエージェントの作成方法に唯一の正解はありません。AI の使い方と同様に、テストと反復を通して環境やシナリオに合う方法を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

カスタムエージェントで次を確認します。

- カスタムエージェントの定義方法。
- カスタムエージェントにタスクを割り当てる方法。

## シナリオ

Tailspin Toys は、視覚的な能力や好みにかかわらず、すべてのユーザーがクラウドファンディングプラットフォームにアクセスできるよう取り組んでいます。ユーザーからのフィードバックでは、テキストと背景のコントラスト不足により、現在のダークテーマを読みにくいと感じる人がいることが分かりました。このアクセシビリティ問題に対処するため、デザインチームはオン・オフを切り替えられる高コントラストモードの実装を依頼しました。

アクセシビリティは重要なため、できるだけ迅速に実装する必要があります。カスタムエージェントを使って機能を生成します。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに作成されています。内容を確認し、Copilot をどのように案内するか理解します。

Codespaceに戻り、アクセシビリティカスタムエージェントファイルを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML フロントマターを確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` を含むフロントマターが必須です。

3. 続くセクションを確認します。
   - アクセシブルなウェブサイトのコード生成時に守るコア責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と間違い。

## Issue を作成して割り当てる

Mission control は、環境内のすべてのエージェントを操作する中央の場所です。Copilot cloud agent にタスクを割り当て、タスクを監視し、作業をリダイレクトして追加の案内を与えられます。まず、高コントラストモードを作成するタスクを Copilot に割り当てます。

1. リポジトリに移動します。
2. Issues タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** を `Add high contrast mode to website` に設定します。
6. **Description** を次に設定します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択します。
9. カスタムエージェント一覧から **Accessibility agent** を選択します。

   ![クラウドエージェントの割り当てでカスタムエージェントとアクセシビリティがハイライトされた画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクを処理します。

## まとめと次のステップ

このレッスンでは、特定のタスクや領域に合わせた専門 AI アシスタントである GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントを使うと、チームの専門知識と規約を再利用可能なエージェントにコード化し、Copilot が特定の作業を効果的に実行できるようになります。

確認した概念は次のとおりです。

- カスタムエージェントの定義方法。
- カスタムエージェントにタスクを割り当てる方法。

Copilot が高コントラストモードの実装を進める間、Mission control から[エージェントセッションの監視と方向付け][next-lesson]を確認します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを使用する準備][org-custom-agents]
- [エンタープライズでカスタムエージェントを使用する準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
