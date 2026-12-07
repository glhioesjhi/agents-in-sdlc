---
title: "演習 4 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の2つの演習では、ユーザー体験の改善と機能追加を目的とする3つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。[GitHub.com のエージェントページ][agents-page]では、オープンな pull request (PR) があるすべてのエージェントタスクを確認できます。実行内容を調べたり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次の作業を行います。

- エージェントページで cloud agent のタスクを監視する。
- 進行中のセッションに指示を送り、新しい機能を依頼する。

## シナリオ

ハイコントラストモードを作成するようエージェントに割り当てた後、ライトモードも追加するよい機会だとチームが考えました。すでにサイトのスタイルを更新し、切り替え機能を追加しているため、同じ作業に含めるのが適切です。ハイコントラストに加えてライトモードも実装するよう、エージェントの作業を調整します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メインパネルと左側のパネルにあるタスク一覧を確認します。次のようなタスクが表示されます。
   - コードベースのドキュメントの更新。
   - ゲーム変更用 API の生成。
   - Web サイトへのハイコントラストモード追加。
3. 実行中のタスクを1つ選択し、Copilot が行った作業を確認します。次のような作業が表示される場合があります。
   - リポジトリのチェックアウト。
   - Copilot が作業する環境の作成。
   - MCP server のセットアップ。
   - タスクを完了するための各種処理。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や実装方法によって異なります。

4. 右側に表示される PR パネルも確認します。ここから PR と変更ファイルを見て、作業をさらに監視できます。

## cloud agent に指示する

実行中のタスクを確認したので、ハイコントラストモードの作業中にライトモードも追加するよう Copilot に依頼します。

1. ハイコントラストモードの追加に関するセッションを選択します。エージェントが付けたタイトルや作業状況によって表示名は異なります。

    ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェントページで、作業中の cloud agent に指示するダイアログを強調表示したスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加したことを確認します。

## Copilot の作業を待つ

Copilot は更新されたタスクに取りかかります。プロンプトを送信した時点で作業中だった手順を終えると、追加のリクエストがワークフローに組み込まれます。

前と同じように完了には数分かかります。それまでに、ここまで学習した内容を振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視してガイドする中心的な場所である Copilot agents ページを確認しました。Mission control で実行中や完了済みのタスクを追跡し、作業内容をレビューして、進行中のタスクに追加の指示を送れます。

学習した内容は次のとおりです。

- Mission control とエージェントページで cloud agent のタスクを監視した。
- 進行中のセッションに指示を送り、新機能を依頼した。

Copilot がアクセシビリティ機能を実装している間に、次は[作成された pull request を反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
