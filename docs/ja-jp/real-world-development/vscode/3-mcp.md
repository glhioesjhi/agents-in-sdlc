---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルター機能を作成しました。pull request を開く前に、ブラウザー上で実際に動作することを確認しましょう。自分でアプリを操作する代わりに、**Playwright MCP server** を接続し、Copilot に実際のブラウザーでテストしてもらいます。その後、ブランチを公開して PR を開きます。

この演習では、次の作業を行います。

- Model Context Protocol (MCP) と、MCP server が Copilot にツールを追加する仕組みを学ぶ。
- Playwright MCP server をワークスペースに追加する。
- Copilot にブラウザー上でフィルター機能を手動テストさせる。
- ブランチを公開して、フィルター機能の pull request を作成する。

## Model Context Protocol (MCP) とは

エージェントモードは、エディターの外部にあるツールにアクセスできると、さらに便利になります。Copilot がそれを実現する仕組みが Model Context Protocol (MCP) です。エージェントが外部のツールやサービスと通信するための標準です。

![エージェントモードの内部構造と、コンテキスト、LLM、MCP server や VS Code 拡張機能が提供するツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部のツールやサービスと通信する仕組みを提供します。MCP を使うと、AI エージェントは外部サービスとリアルタイムで通信できます。resources を使って最新情報にアクセスしたり、tools を使ってユーザーに代わる操作を行ったりできます。

tools と resources は、AI エージェントと外部のツールやサービスをつなぐ MCP server を通じて利用します。MCP server は、エージェントと外部ツール (既存の API や NPM パッケージなどのローカルツール) 間の通信を管理します。各 MCP server は、エージェントが利用できる tools と resources のセットを提供します。

よく使われる MCP server には次のものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API にアクセスできます。AI エージェントはリポジトリの作成や更新、Issue や pull request の管理などを行えます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化機能を提供します。AI エージェントは Web ページへの移動、フォームへの入力、ボタンの選択などを行えます。

さまざまなツールやリソースを提供する MCP server がほかにもあります。GitHub は、エコシステム内での発見や貢献を促進するために [MCP registry](https://github.com/mcp) をホストしています。

> [!CAUTION]
> セキュリティ上、MCP server はプロジェクト内のほかの依存関係と同様に扱ってください。利用前にソースコードを確認し、発行元を検証し、セキュリティ上の影響を考慮します。信頼できる MCP server だけを使用し、機密リソースや操作へのアクセスを許可するときは注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースで利用する MCP server を設定します。

1. codespace で `.vscode/mcp.json` を開きます。
2. `github` server がすでに設定されていることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` の設定はプロジェクトテンプレートに含まれています。そのため、前の演習で Copilot が Issue のバックログを読み取れました。これは[リモート GitHub MCP server][remote-github-mcp-server]を使用します。ローカルにインストールする必要はなく、VS Code が HTTP で接続し、Copilot が最初にツールを使うときに GitHub で認証します。

## Playwright MCP server を追加する

次に、2つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できるブラウザーを提供します。機能をテストするのに役立ちます。

1. `.vscode/mcp.json` の `github` と同じ階層に `playwright` の設定を加え、次のようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` server とは異なり、`playwright` はローカルの server です。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` は、画面を表示せずにブラウザーを動かすためのオプションです。デスクトップ環境がない codespace ではこの設定が必要です。

> [!NOTE]
> Tailspin Toys では E2E テストに Playwright を使うため、Playwright が必要とするブラウザーも通常はインストール済みです。ブラウザーが見つからないと Copilot が報告した場合は、`npx playwright install chromium` を実行して再試行するよう依頼します。

## server を起動して信頼する

VS Code は必要に応じて MCP server を起動します。Copilot が初めて server のツールを使うときに起動し、信頼するかどうかを尋ねます。

1. `.vscode/mcp.json` の `playwright` 設定の上に表示される **Start** 操作を選択し、server を起動して設定を確認します。
2. VS Code から server を信頼するか尋ねられたら、設定を確認して信頼を選択し、server を起動します。

手動で起動する必要はありません。次の手順で Copilot が初めてツールを使うときに、VS Code が server を起動し、信頼を確認します。

## フィルター機能をテストする

[Playwright MCP server][playwright-mcp-server] を使うと、Copilot が実際のブラウザーを操作できます。自分でアプリを操作しなくても、エージェントがページを開き、移動してフィルターを適用し、結果を確認して要約できます。会話を離れずに機能を確認する方法です。

Playwright MCP server はスクリーンショットではなく、ページの[アクセシビリティツリー][playwright-mcp-server]を使います。エージェントは、支援技術と同じように、ラベル付きのボタン、リンク、リスト項目などの構造化された要素を判断します。そのため、機能確認をアクセシビリティの簡易チェックにも活用できます。

server を接続し、アプリを起動した状態で、次のプロンプトを Copilot に送ります。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server を使ってブラウザーを起動し、手順に沿って操作して結果を報告します。報告内容を Issue の受け入れ条件に照らし合わせます。問題があれば、追加の質問をするか、PR を開く前にコードの修正を依頼します。

> [!NOTE]
> テストするにはアプリを `http://localhost:4321` で実行しておく必要があります。開発サーバーを停止している場合は、プロンプトを送る前に再起動します。Playwright MCP server を初めて使うときにブラウザーのダウンロードが必要な場合があります。見つからないと報告された場合は、`npx playwright install chromium` を実行して再試行するよう依頼します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開して pull request を作成する

機能が動作することを確認できたので、チームでレビューする pull request (PR) を開きます。まず `filtering-vscode` ブランチを公開します。

1. codespace の **Source Control** パネルに移動し、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンを選択してコミットメッセージを生成します。

   ![変更内容を表示する Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリに push します。

## pull request を作成する

GitHub.com や GitHub コマンドラインインターフェイス (CLI) など、PR を作成する方法はいくつかあります。GitHub Copilot を利用しているため、PR の作成も依頼しましょう。Copilot は関連する Issue を見つけ、PR に関連付けられます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. GitHub のツールを利用できるよう、エージェントドロップダウンで **Agent** が選択されていることを確認します。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 情報の取得や操作を行うため **Continue** の選択を求められたら、必要に応じて選択します。GitHub ツールを初めて使う場合は GitHub への認証を求められることがあります。画面の案内に従います。
5. Copilot が Issue を検索し、該当のものを見つけて PR を作成します。
6. Copilot が作成したリンクを選択して PR を確認します。まだマージしないでください。

## まとめと次のステップ

この演習では、次の内容を学習しました。

- Model Context Protocol (MCP) と、MCP server が Copilot にツールを追加する仕組みを学んだ。
- Playwright MCP server をワークスペースに追加した。
- Playwright MCP server でブラウザー上のフィルター機能をテストした。
- ブランチを公開して、フィルター機能の PR を作成した。

機能のテストに MCP server を使いました。Copilot の機能を拡張する方法は MCP だけではありません。次は、アクセシビリティレビューなど、対象を絞ったタスクを効率化する[カスタムエージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
