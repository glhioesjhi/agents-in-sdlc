---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を利用するとき、コンテキストは重要です。タスクを特定の方法で実行する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合、その情報にアクセスできるようにしましょう。[指示ファイル][instruction-files]を使うと、Copilot に必要な作業だけでなく、その実行方法も伝えられます。

この演習では、次の作業を行います。

- リポジトリのカスタム指示とパス固有の指示ファイルを使い、プロジェクトのコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot にどのように渡されるかを確認する。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加する。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では指示の変更前後に同じプロンプトを実行しません。Copilot cloud agent は GitHub Issue で非同期に作業するため、影響をリアルタイムに並べて示すのが難しいためです。このハーネスの後半で cloud agent が作成した pull request をレビューし、指示ファイルの影響を確認します。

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

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送信される単一の指示ファイルです。技術スタック、構築中のもの、ベストプラクティスなど、ほとんどのチャットや CLI のリクエストに関係するプロジェクトレベルの情報を記載します。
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

リポジトリには中心となる `copilot-instructions.md` と、タスク用の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で確認しましょう。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** には **GitHub Actions Workflows** のガイダンスも含まれます。これらの指示は Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データレイヤー、テストなどに関するファイルを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` フロントマターを確認します。これはリポジトリのルートからの相対 glob を指定します。ここでは、`**/*.test.ts` に一致する TypeScript のテストファイルなどが対象です。
5. このプロジェクトの単体テスト作成に関する固有の指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾まで読みます。`unit-tests.instructions.md` などの指示ファイルや、プロジェクト内の既存ファイルへのリンクに注目してください。大きな指示を小さく再利用可能なファイルに分け、Copilot にコード生成時の例を示せます。そこに記載されたパスは、リポジトリのルートではなく指示ファイルの場所が基準です。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトの標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で TSDoc コメントとファイルヘッダーを追加します。

## リポジトリ全体に適用する標準を追加する

ここで編集するのは、コード内に TSDoc コメントとファイルレベルのコメントヘッダーを含めるという、プロジェクト全体のルールです。後の演習で Issue を割り当てると、cloud agent がこの指示を読み込みます。

編集の前にブランチを作成します。cloud agent は Issue の対象ブランチから指示を読み取りますが、作業を分けるためにここではブランチを使います。

1. codespace のターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` はプロジェクトレベルの情報を Copilot に提供します。コーディング標準を追加して、コード提案を改善しましょう。

1. `.github/copilot-instructions.md` を開きます。
2. 27行目付近にある **Code formatting requirements** セクションを見つけます。コーディング標準は記載されていますが、インラインのドキュメント要件がないため、ここで追加します。
3. 既存の標準の直後に、ファイルヘッダーと TSDoc コメントを追加する次の行を挿入します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ全体に適用する指示は `.github/copilot-instructions.md` に、言語やファイル種類、タスクごとの指示は `*.instructions.md` に記述できます。TSDoc コメントのルールのようなプロジェクト標準には、リポジトリレベルのファイルが適しています。

## 指示の変更をコミット、push、マージする

Cloud agent は Issue の対象ブランチにある指示ファイルを読み込みます。次の演習で Issue を Copilot に割り当てると、Copilot は `main` からブランチを作成します。そのため、指示ファイルの変更を `main` にマージしておく必要があります。

1. ファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けた pull request を開き、マージします。次の演習で Issue を割り当てるとき、cloud agent が更新済みの指示を読み込みます。

> [!TIP]
> ワークショップでは `main` に直接作業してもかまいません。その場合はブランチを作成せず、変更を `main` に直接コミットします。ブランチの手順は、実際のプロジェクトでの作業に近づけるために含まれています。

## まとめと次のステップ

Copilot がこのプロジェクトの指示を取得する仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。残りのハーネスで cloud agent が作成する pull request を確認するときに、この標準の影響を確認できます。

次は[初めての Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示のベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot - 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
