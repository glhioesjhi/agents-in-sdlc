---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を利用するとき、コンテキストは重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合、その情報にアクセスできるようにしましょう。Copilot に特定のコンテキストを与える方法はいくつかあります。重要な方法の1つが[指示ファイル][instruction-files]です。コード生成の指針を提示できます。

この演習では、次の作業を行います。

- リポジトリのカスタム指示とパス固有の指示ファイルを使い、プロジェクトのコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot にどのように渡されるかを確認する。
- 現在の指示を使って、フィルタリング機能の最初のデータ部分となるパブリッシャーヘルパーを生成する。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加する。
- 同じプロンプトを再実行し、生成コードが新しい標準に従うことを確認する。
- 指示ファイルの更新とフィルタリング機能の一部を `main` にコミットし、次の演習で更新後のガイダンスを Copilot が利用できるようにする。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot の出力は確率的です。この演習では、出力の文字列を完全に一致させるのではなく、指示の更新後に動作がどう変わるかを確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインと要件があります。内容は次のとおりです。

- データレイヤーには必ず単体テストを用意する。
- UI はダークモードにし、現代的な見た目にする。
- コードのドキュメントには TSDoc コメントを追加する。
- ファイルの先頭に、そのファイルの役割を説明するコメントブロックを追加する。

指示ファイルを使い、これらのプラクティスに沿って作業するために必要な情報を Copilot に与えます。

### カスタム指示

カスタム指示を使うと、コーディングスタイルなどのコンテキストと希望を Copilot に伝えられます。コーディング規約、ライブラリ、コードに含めるコメントの種類を指定すれば、より適切な提案やコードスニペットを得るための指針になります。リポジトリ全体に適用する指示や、タスクレベルで特定のファイル種類に適用する指示を作成できます。

指示ファイルには2種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送信される単一の指示ファイルです。使用する技術スタック、開発中のもの、ベストプラクティスなど、ほとんどのチャットや CLI のリクエストに関係するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種類に対応する指示ファイルです。TypeScript や Astro などの言語、UI コンポーネントの作成、単体テストの作成などを対象にできます。

> [!NOTE]
> IDE で作業する場合、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの指示と `applyTo` フロントマターを持つ `*.instructions.md` ファイルをコード生成に利用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、別の規約による指示ファイルにも対応しています。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルの作成に関する詳しい説明はこのワークショップの範囲外です。サンプルプロジェクトのファイルは代表的な構成を示しています。基本的には、次の点を意識します。

- `copilot-instructions.md` には、構築中のものやプロジェクト構成、全体に適用するコーディング標準など、プロジェクトレベルのガイダンスを記載する。
- `*.instructions.md` は、単体テスト、Astro コンポーネント、データレイヤーなどのファイル種類、または特定のタスクに関する指示に使う。
- 自然な言葉で、明確なガイダンスを記述する。望ましいコードと望ましくないコードの例も示す。

指示ファイルの作成方法は1つに決まっているわけではなく、AI の使い方も同様です。プロジェクトに合う方法は試しながら見つけましょう。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な指示ファイルを用意すると役立ちます。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスクに対応するファイルがあります。
>
> Copilot に指示ファイルを作成してもらうこともできます。利用する環境によって操作は異なります (VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init` など)。必要な場合は、各環境の演習で説明します。
>
> テンプレートや開始点を探す場合は、指示ファイルやカスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリには、中心となる `copilot-instructions.md` と、さまざまなタスク用の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には、ネストされた **GitHub Actions Workflows** のガイダンスがあります。これらの指示は Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro、Drizzle データレイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、リポジトリのルートを基準とする glob を指定しています。ここでは、`**/*.test.ts` に一致する TypeScript のテストファイルなどが対象です。
5. このプロジェクトの単体テスト作成に関する固有の指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾まで読みます。`unit-tests.instructions.md` などの指示ファイルや、既存のプロジェクトファイルへのリンクに注目してください。大きな指示を小さく再利用可能なファイルに分け、Copilot がコード生成時に参照する例を示せます。ここに記載されたパスは、リポジトリのルートではなく指示ファイルの場所が基準です。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトの標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で TSDoc コメントとファイルヘッダーを追加します。

## 変更用ブランチを作成する

変更に取りかかる前に、新しいブランチを作成します。

1. 前の演習で使用した codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

カスタム指示の影響を確認するため、まず現在の指示ファイルを使った状態でプロンプトを送信します。その後、指示ファイルを更新して同じプロンプトをもう一度送信し、違いを見ます。

1. 前の演習で開いたエディタータブを閉じ、Copilot が必要なコンテキストだけを取得するようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーを配置する場所を Copilot に伝えます。
3. Chat ビューのエージェントドロップダウンから **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べ、ヘルパーファイルとテストなどのコードを更新します。
6. 提案されたヘルパーが、最初の引数に `db` クライアントを受け取る型付き関数であり、型付きのパブリッシャー配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` の規約によるものです。
7. 提案されたコードには TSDoc コメントとファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもドキュメントコメントを追加する場合があります。その場合も問題ありません。指示を更新した後に一貫性が向上することを確認するのが目的です。

## リポジトリ全体に適用する標準を追加する

`.github/copilot-instructions.md` は、プロジェクトレベルの情報を Copilot に提供します。コード提案の質を高めるため、リポジトリのコーディング標準を追加します。

1. `.github/copilot-instructions.md` を再度開きます。
2. 27行目付近にある **Code formatting requirements** セクションを見つけます。ここには既存のコーディング標準が記載されていますが、コード内のドキュメントに関する規則はありません。
3. 既存の標準の直後に、ファイルヘッダーと TSDoc コメントの追加を Copilot に指示する次の行を挿入します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ全体に適用する指示は `.github/copilot-instructions.md` に、言語やファイル種類、タスクごとの指示は `*.instructions.md` に記述できます。TSDoc コメントの規則のようなプロジェクト全体の標準には、リポジトリレベルのファイルが適しています。

## 同じプロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して新しい会話を開始します。
2. `src/lib/publishers.ts` を選択し、Copilot に対象ファイルを伝えます。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 関数に、次のような TSDoc コメントが追加されていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しいプロジェクト標準に従うよう Copilot をガイドし、次の演習で利用する実際のコードに適用できました。

## 指示と変更をコミットしてブランチを push する

指示ファイルもほかの資産と同じようにソース管理します。指示の変更とヘルパーをコミットして、リポジトリにブランチを push します。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押し、新しいターミナルを開きます。
2. 指示の変更とヘルパーがあることを確認します。

   ```bash
   git status
   ```

3. 指示の変更と、ヘルパーの基盤として Copilot が変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加ファイルが表示された場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## pull request を作成してマージする

ブランチを push したら、バックログのドキュメント標準に関する Issue に関連付けて pull request を作成します。GitHub のツールがすでに接続されているため、Copilot に Issue を探し、Issue を解決する PR を作成して、マージするよう依頼します。

> [!NOTE]
> Copilot に GitHub 上の操作を依頼する最初の演習です。プロジェクトテンプレートには GitHub のツールがあらかじめ設定されています。Copilot が初めてツールを使うとき、VS Code で GitHub へのサインインを求められる場合があります。画面の案内に従って認証してください。後の演習では、この接続の仕組みである Model Context Protocol を確認します。

1. codespace 内の Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェントピッカーで **Agent** が選択されていることを確認します。
3. 指示ファイルの更新に関する Issue を探し、現在のブランチから PR を作成して、指示の更新とパブリッシャーヘルパーの基盤を説明するよう Copilot に依頼します。

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue の検索と PR の作成を開始します。
5. Copilot に GitHub 操作の許可を求められたら、コマンドを確認して、適切な場合は **Allow** を選択します。
6. PR が作成されたら、次のプロンプトで PR をマージしてブランチを `main` に戻すよう依頼します。

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作やシェルコマンドの許可を求められたら、内容を確認してから許可します。

GitHub Copilot の助けを借りて pull request を作成し、マージできました。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを取得する方法を確認し、VS Code の Copilot Chat を使って次の作業を行いました。

- 既存の指示を使ったコード生成を依頼し、Copilot の出力を確認した。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加した。
- 同じプロンプトを再実行し、提案されたコードが新しい標準に従うことを確認した。
- 指示の更新とヘルパーの基盤を `main` に取り込み、次の演習で使えるようにした。

次は[エージェントモード][next-lesson]を使い、Copilot にコードベース全体の新機能を追加してもらいます。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示のベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot - 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
