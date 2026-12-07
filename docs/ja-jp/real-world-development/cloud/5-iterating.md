---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加を目的とする複数のタスクで GitHub Copilot を使いました。コードへのドキュメント追加、デザインチーム向けの関連ゲーム機能、ハイコントラストとライトモードを切り替えるアクセシビリティ機能を依頼しました。コードの変更を確認し、必要ならフィードバックを送って Copilot の作業を改善しましょう。

### シナリオ

これまでに何度も確認したとおり、生成 AI を利用してもソフトウェア設計と DevOps の基本は変わりません。生成コードをレビューし、通常の DevOps プロセスに従います。チームメンバーがレビューできるようにする前に、Copilot が作成したドキュメント、関連ゲーム機能、アクセシビリティ機能を確認しましょう。

## GitHub Copilot cloud agent とセキュリティ

Copilot cloud agent は監督なしで非同期にタスクを実行するため、安全を保つためのセキュリティ上の制約があります。

- Copilot はリポジトリに対する読み取りアクセス権を持ち、書き込みは作業に使うブランチに**限定**されます。
- cloud agent は GitHub Actions 内で動作し、作業用の独立した一時環境を作成します。
- GitHub Actions のワークフローを実行するには、人間による承認が必要です。
- [外部リソースへのアクセスは既定で制限][agent-firewall]されています。MCP server も対象です。

## 生成されたドキュメントをレビューする

最初に、GitHub Copilot cloud agent が作成したコードへのドキュメント追加 PR を確認します。github.com の標準的な PR 画面を使用します。

> [!NOTE]
> PR に GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。MCP server などの外部リソースへのアクセスは既定で制限されているため、これは**想定どおり**です。必要であれば、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** などのタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が付いています。作業が完了するまで待ってください。数分かかることがあります。その間に休憩したり、これまでに学習した内容を振り返ったりできます。

4. PR の準備ができたら **Files changed** タブを選び、変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. TSDoc コメントなど、更新されたコードとドキュメントを確認します。変更内容は環境によって異なります。

    変更を確認するときは、演習 2 の最初に確認したカスタム指示ファイルによる TSDoc コメント、TypeScript の規約、コメントヘッダーに注目してください。

6. 更新内容を確認して問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローの承認待ちを示す表示を探します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

    ![Approve and run workflows ボタン](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが追加されます。問題がなければ、単一 Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot との PR 作業は一方通行ではありません。チームメンバーと同様に、PR のコメントやコードのインラインコメントで Copilot をタグ付けできます。Copilot はコメントを確認し、対応するための新しいセッションを開始します。結果は確率的であり、必ず同じ内容を依頼できるとは限りません。次のような追加依頼を検討してください。

- コードファイルの先頭に、内容を簡潔に説明するコメントヘッダーを追加する。
- TypeScript と Astro のファイルに TSDoc コメントを追加する。
- Astro アプリの構成を説明する README を作成する。

1. 上記の例などを使い、生成されたドキュメントの変更を依頼するコメントを追加します。ほかのユーザーをタグ付けするように **@copilot** を指定します。
2. **View Session** を選択して、Copilot が作業する様子を確認します。Copilot は変更用の新しいセッションを開始します。
3. **Back to pull request** を選択すると PR に戻れます。

    ![Back to pull request ボタン](../../../_images/ex7-back-to-pr.png)

4. Copilot の変更が完了すると、新しいコミットが PR に表示されます。
5. **Files changed** タブを選択し、変更を確認します。

満足するまで改善を依頼できます。問題がなければ、ドラフト PR をレビュー可能な状態にし、`main` ブランチにマージします。

![PR をレビュー可能な状態にする操作](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

次に、ゲーム詳細ページに関連ゲームを表示する Issue について、Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルの PR を選択します。
4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 更新内容を確認して問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. ワークフローの承認待ちを示す表示を探します。
7. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows ボタン](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄にワークフローが追加されます。問題がなければ、単一 Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動テストできます。codespace に移動してターミナルを開き、Copilot が作成したブランチ名 (例: **copilot/fix-8**) に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot は関連ゲーム機能を作成しました。前と同じように、Copilot cloud agent に追加の更新を依頼できます。たとえば、表示する関連ゲームの数を変更したり、コメントヘッダーと TSDoc コメントを追加したりできます。この Issue はカスタム指示の更新**前**に割り当てたため、指示の適用を追加で依頼する場合があります。PR の **Conversation** タブにコメントを追加すると、Copilot が新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティカスタムエージェントで実装した機能をレビューします。この PR には、演習 3 で依頼したハイコントラストモードと、演習 4 の Mission control から追加を依頼したライトモードの両方が含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が付いています。作業が完了するまで待ってください。数分かかる場合があります。

4. **Files changed** タブを選択して、生成されたコードを確認します。
5. 実装をレビューします。特に次の点を確認します。
   - モードを切り替える UI コンポーネント。
   - ユーザー設定を維持する local storage の使い方。
   - ハイコントラストモードとライトモードの CSS またはスタイルの変更。
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)。
   - モード切り替えを管理する JavaScript/TypeScript コード。

6. 更新内容を確認して問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローの承認待ちを示す表示を探します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows ボタン](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが追加されます。問題がなければ、単一 Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。
10. **任意:** Codespace でこのブランチに切り替え、アクセシビリティ機能を手動テストできます。codespace に移動し、ターミナルを開いて、Copilot が作成したブランチ名に置き換えて次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    続いてアプリを起動し、ハイコントラストとライトモードの切り替えが動作し、ページを再読み込みしても設定が維持されることをブラウザーで確認します。

アクセシビリティカスタムエージェントが、Copilot にアクセシビリティのベストプラクティスに沿うようガイドしたことを確認できます。アクセシビリティ上の問題や改善点があれば、前の PR と同じようにコメントで **@copilot** をタグ付けして変更を依頼できます。

## 任意の演習 - さらにタスクを委任する

cloud agent に実際のバックログ作業を依頼し、その間にほかの作業を進める習慣を身につけましょう。リポジトリに Issue を追加して、Copilot に割り当てます。たとえば次のようなタスクがあります。

- ゲーム詳細ページに支援者向け問い合わせフォームを追加する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンでは、次の作業を行いました。

- **リポジトリに用意されたカスタム指示ファイルを確認し**、後で cloud agent の出力に影響することを確かめた。
- **Copilot cloud agent に Issue を割り当て**、環境の準備、計画、非同期の実行を確認した。
- **アクセシビリティ用のカスタムエージェントを作成して使い**、ハイコントラストとライトモードの切り替えを追加した。
- **Copilot agents ページを Mission control として使い**、アクセシビリティセッションを監視して作業中に調整した。
- **cloud agent の pull request をレビューして反復し**、`@copilot` に変更を依頼して、ワークフローを承認した。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。ほかの環境のハーネスでは、この演習で学んだ内容をさらに確認できます。

- 🖥️ **[VS Code ハーネス](../../vscode/)**: IDE から直接 Copilot Chat のエージェントモードと MCP 統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)**: Plan と Autopilot、エージェントスキル、QA カスタムエージェント、Playwright MCP、Agent Merge、cloud agent への任意の `/delegate` を使い、ターミナルからレビュー済みの変更を2つ作成します。

自分のリポジトリでは、次のアイデアを試してください。

- リファクタリングやテストカバレッジの Issue を cloud agent に割り当てる。
- 別の分野向けにカスタムエージェントを作る。
- 異なるスタック用に `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを設定する][agent-firewall]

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
