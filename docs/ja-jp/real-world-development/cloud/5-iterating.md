---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加という複数のタスクで GitHub Copilot と作業しました。コードへのドキュメント追加、デザインチーム向けの関連ゲーム機能、高コントラストモードとライトモード切り替えを含むアクセシビリティ機能の実装を依頼しました。コード変更を確認し、必要に応じてフィードバックを Copilot に提供して改善します。

### シナリオ

繰り返し説明したように、生成 AI を導入してもソフトウェア設計と DevOps の基本は変わりません。生成されたコードは常にレビューし、通常の DevOps プロセスに沿って確認します。そのため、チーム全体でレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関する GitHub Copilot の提案をレビューします。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は監督なしで非同期にタスクを実行するため、安全を保つために特定のセキュリティ制約があります。

- Copilot はリポジトリへの読み取り権限と、コード作成に使用するブランチへの書き込み権限だけを持ちます。
- cloud agent は GitHub Actions 内で実行され、作業用の一時的な環境を作成します。
- GitHub Actions ワークフローは実行前に人の承認が必要です。
- 外部リソースへのアクセスは、MCP サーバーを含め、デフォルトで制限されています。[クラウドエージェントのファイアウォール制限について](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)

## 生成されたドキュメントを確認する

GitHub Copilot cloud agent が生成した最初のプルリクエスト (PR)、コードへのドキュメント追加から確認します。このタスクには github.com の標準 PR インターフェイスを使用します。

> [!NOTE]
> PR を確認すると、GitHub Copilot がファイアウォールによってブロックされたという警告が表示される場合があります。これは想定される動作です。外部リソース、外部 MCP サーバーへの呼び出しを含むアクセスはデフォルトで制限されています。必要に応じて、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して PR 一覧を開きます。
3. **Add missing documentation** に類似したタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PRには **[WIP]** フラグが表示されます。その場合は Copilot の作業完了を待ちます。数分かかる場合があるため、休憩するか、これまでの学びを振り返ってください。

4. PR が準備できたら **Files changed** タブを選択し、変更を確認します。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく作成された TSDoc ドキュメントコメントなどの更新コードを確認します。正確な変更は場合によって異なります。

   TSDoc コメント、TypeScript規約、コメントヘッダーに注目してください。これらは演習 2 の開始時に確認したカスタム instruction ファイルから得られます。

6. 更新内容を確認して問題ない場合は、**Conversation** タブに戻り、下までスクロールします。
7. 一部のワークフローが承認待ちになっていることが示されます。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行](../../../_images/shared-approve-workflows.png)

9. ワークフローが PR のチェックセクションでキューに入ります。問題なければ、単一の Astro アプリのプロジェクトチェックが通過します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

PR で Copilot と作業することは一方向ではありません。チームメンバーと同様に PR 内やコードのインラインコメントで Copilot をタグ付けできます。コメントを認識すると Copilot が新しいセッションを開始し、変更を適用します。結果は非決定的であるため、依頼内容を一律に指定することはできません。依頼例は次のとおりです。

- 各コードファイルの先頭に目的を簡潔に説明するコメントヘッダーを追加する。
- TypeScript ファイルと Astro ファイルに TSDoc ドキュメントコメントを追加する。
- Astro アプリの構造を説明する README を作成する。

1. コードベースで確認したいドキュメント変更を依頼し、他のユーザーと同様に **@copilot** をタグ付けします。上記の案または他の提案を使ってください。
2. **View Session** を選択し、Copilot の作業を確認します。Copilot が更新用の新しいセッションを開始する様子を確認します。
3. **Back to pull request** を選択して PR に戻ります。

   ![PR に戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、PR に新しいコミットが表示されます。
5. **Files changed** タブを選択して変更を確認します。

満足するまで反復できます。問題ない場合は PR を draft から ready に変更し、main ブランチへマージします。

![PR をレビュー準備完了に変更](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue を解決するため、Copilot が生成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** に類似したタイトルの PR を選択します。
4. **Files changed** タブを選択し、生成されたコードを確認します。
5. 更新内容を確認して問題ない場合は、**Conversation** タブに戻り、下までスクロールします。
6. 一部のワークフローが承認待ちになっていることが示されます。
7. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行](../../../_images/shared-approve-workflows.png)

8. チェックセクションでワークフローがキューに入ります。問題なければ、単一の Astro アプリのプロジェクトチェックが通過します。完了まで数分かかる場合があります。
9. **任意:** Codespaceでこのブランチに切り替えて、関連ゲーム機能を手動テストできます。Codespace でターミナルを開き、次のコマンドを実行します (`<branch-name>` は Copilot が作成したブランチ名、たとえば **copilot/fix-8** に置き換えます)。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot が関連ゲーム機能を構築しました。前回と同様に、Copilot cloud agent と反復的に作業して更新を依頼できます。たとえば、表示する関連ゲーム数を調整したり、コメントヘッダーと TSDoc ドキュメントコメントを追加したりできます (カスタム指示の更新**前**に割り当てたことを思い出してください)。**Conversation** タブにコメントを追加すると、Copilot が新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティカスタムエージェントを使って実装されたアクセシビリティ機能をレビューします。この PRには、演習 3で割り当てた高コントラストモードと、演習 4で Mission control から依頼したライトモードの両方が含まれるはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** に類似したタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PRには **[WIP]** フラグが表示されます。その場合は Copilot の作業完了を待ちます。数分かかる場合があります。

4. **Files changed** タブを選択し、生成されたコードを確認します。
5. 特に次の点を確認します。
   - モード切り替え用のトグル UIコンポーネント。
   - ユーザー設定を保持する local storage の使用。
   - 高コントラストモードとライトモードの CSS/スタイル変更。
   - アクセシビリティ属性 (ARIAラベル、キーボードナビゲーションなど)。
   - モード切り替えを管理する JavaScript/TypeScript コード。

6. 更新内容を確認して問題ない場合は、**Conversation** タブに戻り、下までスクロールします。
7. 一部のワークフローが承認待ちになっていることが示されます。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行](../../../_images/shared-approve-workflows.png)

9. チェックセクションでワークフローがキューに入ります。問題なければ、単一の Astro アプリのプロジェクトチェックが通過します。完了まで数分かかる場合があります。
10. **任意:** Codespaceでこのブランチに切り替えて、アクセシビリティ機能を手動テストできます。Codespace でターミナルを開き、次のコマンドを実行します (`<branch-name>` は Copilot が作成したブランチ名に置き換えます)。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   アプリケーションを起動し、ブラウザーで高コントラストモードとライトモードの切り替えが期待どおり動作し、ページ再読み込み後も保持されることを確認します。

アクセシビリティカスタムエージェントが、アクセシビリティのベストプラクティスに沿った機能実装を Copilot に案内したことに注目してください。アクセシビリティ上の懸念や改善点があれば、前の PR と同様にコメントで **@copilot** をタグ付けして更新を依頼できます。

## 任意演習 —委任を続ける

Cloud agent は、実際のバックログ項目を引き渡して他の作業に集中できる場合に最も効果的です。習慣を作るため、リポジトリに Issue を追加して Copilot に割り当ててください。例:

- ゲーム詳細ページに支援者向けの関心登録フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent コースを完了しました。これらのレッスン全体で、次を行いました。

- **リポジトリに含まれるカスタム instruction ファイルを確認**し、後で cloud agent の出力への影響を確認した。
- **Issue を Copilot cloud agent に割り当て**、環境セットアップ、計画、非同期実行を確認した。
- アクセシビリティ用**カスタムエージェントを作成して使用**し、高コントラストモードとライトモードを追加した。
- **Copilot エージェントページを Mission control として使用**し、アクセシビリティセッションを監視・方向付けした。
- **cloud agent のプルリクエストをレビューして反復改善**し、`@copilot` を使って変更を依頼し、ワークフローを承認した。

## レビューと次のステップ

Cloud agent コースを完了しました。さらに確認する場合は、ほかのコースでここで実践した内容を補完できます。

- 🖥️ **[VS Code コース](../../vscode/)** — IDEで Copilot Chat のエージェントモードと MCP 統合を確認します。
- 💻 **[CLI コース](../../cli/)** — Plan モード、Autopilot モード、エージェントスキル、QA カスタムエージェント、Playwright MCP、Agent Merge、任意の `/delegate` cloud agent ブリッジを使って、レビュー済みの 2 件の変更をターミナルから提供します。

自分のリポジトリでは、次の追加案を試してください。

- リファクタリングまたはテストカバレッジの Issue を cloud agent に割り当てる。
- 別の領域向けにカスタムエージェントを作成する。
- 別のスタック向けに `copilot-setup-steps.yml` をセットアップする。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agentセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agentファイアウォールの設定][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
