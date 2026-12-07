---
title: "演習 2 - Copilot エージェントモードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリの小さな更新でも、複数のファイルを変更し、テストを実行する必要があることがよくあります。開発者は通常、必要なファイルを探して変更し、テストを実行し、問題をデバッグして、変更漏れがあればさらに修正します。作業は何度も続きます。

ここで役立つのが Copilot エージェントモードです。

Copilot エージェントモードは、IDE 内でより自律的に作業します。開発者と同様に、プロジェクト構成を調べ、必要な更新を行い、テストなどのタスクを実行して、見つかった問題を自動的に修正します。エージェントモードを使って、サイトに新機能を追加してみましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードとクラウドエージェントは別の利用形態です。エージェントモードは IDE 内で動作し、すばやいフィードバックと対話を可能にします。クラウドエージェントはチームの一員のように非同期で動作し、Issue や pull request を介してやり取りします。

この演習では、次のことを学習します。

- Copilot エージェントモードがプロジェクトを調査し、関連ファイルを特定して、複数ファイルを連携して変更する方法。
- UI とデータレイヤーにまたがる新機能の実装方法。
- コードベースにマージする前に、Copilot が生成した変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリーとパブリッシャーで絞り込めるようにします。前の演習ではパブリッシャーヘルパーを追加しました。ここでは、Copilot エージェントモードを使ってデータレイヤー、UI、テストを完成させます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。

この Web サイトは、開発者向けテーマを持つボードゲームのクラウドファンディングプラットフォームです。ゲームを一覧表示し、詳細を表示できます。単一の Astro アプリで、ビルド時にページを静的 HTML として生成します。ページは Drizzle ORM を介して frontmatter からローカル SQLite データベースを直接参照します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、インタラクティブ機能には標準 DOM API を使う小規模な Astro `<script>` を使用します。

### Web サイトを起動する

Web サイトを簡単に起動するため、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace で次の手順を実行します。

1. 前の演習で使った Codespace に戻ります。`main` ブランチに戻っているはずです。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、Codespace 内に新しいターミナルを開きます。
3. フィルター機能用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くか尋ねるダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルの `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して Web サイトを開きます。

> [!NOTE]
> codespace でターミナルの localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動転送されます。これは Web サーバーをホストする codespace へのプライベートトンネルです。

### Web サイトを確認する

Web サイトを起動したら、機能を確認します。主な機能は次のとおりです。

- **ホームページ**: ボードゲームの一覧と、タイトル、画像、説明を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリーなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選び、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加して改善しましょう。テンプレートからプロジェクトを作成すると、Issue のバックログも自動的に用意されます。GitHub Copilot にバックログを確認してもらいます。

1. Chat ビューのエージェントドロップダウンから **Agent** を選択します。エージェントは自律的に計画し、複数ファイルを編集し、ターミナルコマンドを実行してツールを呼び出します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨しているわけではありません。作成時に Claude Sonnet 4.5 を使用したため、手順に含めています。提案の一貫性を高める意図がありますが、LLM の出力は確率的であり、表示される提案が異なるのは正常です。

> [!NOTE]
> 確率的な性質により、Copilot は別の MCP コマンドを使う場合がありますが、同じタスクを完了できるはずです。

3. 次のプロンプトを Copilot に送信して、バックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. すべての Issue を一覧表示するコマンドを実行するため **Continue** を選択します。
5. 生成された Issue の一覧を確認します。

Copilot が、ユーザーに最も役立つと思われる項目を優先順位付けしたことに注目してください。

## 指示ファイルを確認する

エージェントにコードを生成させる前に、作業のコンテキストを Copilot に提供する指示ファイルを確認します。Web サイトの機能追加方法に関する情報を含む [UI 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使用します。

1. codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加に関する全体的なガイダンスを確認します。内容には次の項目が含まれます。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト容易性、アクセシビリティの原則。
   - Astro、Tailwind CSS、Drizzle などのファイル固有の指示へのリンク。

> [!TIP]
> 指示ファイルから別の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルの場所を基準とします。指示を再利用し、大きな内容を小さく分割して、参照する例を示せます。

## フィルタリング機能を実装する

フィルタリングを完成するには、少なくとも次の3種類の更新が必要です。

- データレイヤー (`src/lib/`) に残りのフィルタリング処理を追加または修正する。
- フィルターの動作を確認するテストを追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

コードベースにマージする前にテストを実行し、成功させる必要もあります。Copilot エージェントモードに作業を依頼しましょう。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選び、UI 指示ファイルを指定します。

   ![UI 指示ファイルの選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログの関連する Issue に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関連するファイルを見つけ、データレイヤー、UI、テストを変更してテストを実行する様子を確認します。

   ![Copilot がプロジェクトファイルを調査している様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行などを行うため、タスクやコードベースによって数分かかることがあります。作業中、エディターに **Keep** と **Undo** が表示される場合があります。完了するとすべての変更に対して操作を選べるため、作業の途中で操作する必要はありません。

7. Copilot に確認されたら、**Continue** を選択してテストを実行します。

   ![Copilot Chat でテスト実行の許可を求めるダイアログを示すスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に停止したり、テストが失敗したりすることがあります。Copilot はエラーを検出しなくなるまでコード生成とテストを繰り返します。

   ![Copilot エージェントモードの完了したチャットセッションを示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いたブラウザーに戻り、新機能を試します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

この演習では、GitHub Copilot エージェントモードで Tailspin Toys に機能を追加しました。次のことを学習しました。

- GitHub Copilot エージェントモードで UI とデータレイヤーに新機能を実装できる。
- Copilot エージェントモードがプロジェクトを調査し、関連ファイルを特定して、複数の変更を調整できる。
- コードベースにマージする前に、Copilot が生成した変更とテストをレビューする必要がある。

次は [Playwright MCP server][next-lesson] で機能をテストし、pull request を作成します。

### ボーナス演習 - ページングを実装する

ゲーム一覧が増えるとページングが必要になります。この演習で学んだことを使い、Copilot にページングを実装するよう依頼します。次の点を検討してください。

- 既存の指示ファイルを使うなど、現在のベストプラクティスに従う。
- ページサイズをユーザーが選べるようにするか、固定値にするか決める。
- 希望する実装に必要なガイダンスをプロンプトに含める。
- Copilot に追加のコンテキストや変更を依頼しながら反復する。これは Copilot を使う通常の流れです。

## リソース

- [Copilot の ask、edit、agent モード: 各モードの役割と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
