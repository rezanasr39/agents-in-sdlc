---
title: "演習 1 - カスタム instructions (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを進める必要がある場合や、Copilot に伝えておくべき背景情報がある場合は、そのコンテキストを利用できるようにしましょう。[Instruction file][instruction-files] でガイダンスを提供すると、Copilot は何をするかだけでなく、どのように実行するかも理解できます。

この演習では、次のことを行います。

- リポジトリのカスタム instructions と、パス単位で適用される instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる方法を確認する。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用される新しい標準を追加する。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では更新前後のプロンプトを比較しません。Copilot cloud agent は GitHub issue を使って非同期で作業するため、リアルタイムで影響を並べて示すのが難しいためです。このハーネスの後半で cloud agent が作成した pull request をレビューするときに、instruction file の影響を確認します。

## Instruction file

### シナリオ

Tailspin Toys には、開発方法に関するガイドラインと要件があります。具体的には、次のとおりです。

- データ レイヤーには、必ず単体テストを用意する。
- UI はダーク モードにし、現代的な見た目にする。
- TSDoc doc comment を使ってコードにドキュメントを追加する。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加する。

instruction file を使い、Copilot がこれらの慣習に沿ってタスクを実行できるようにします。

### カスタム instructions

カスタム instructions を設定すると、コーディング スタイルや希望を Copilot に伝え、より適切な提案やコード スニペットを得られます。好みのコーディング規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体、または特定の種類のファイルに対して instructions を作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に渡される単一の instruction file です。Copilot へのチャットや CLI のリクエストの大半に関係する、プロジェクト レベルの情報を記載します。技術スタック、開発内容の概要、ベスト プラクティス、全体的なガイダンスなどです。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル形式に対して作成できます。TypeScript や Astro などの言語、UI コンポーネントの作成や単体テストの作成などのタスクに関するガイドラインを記載できます。

> [!NOTE]
> IDE で作業する場合、instruction file がコード生成に使われるのは Copilot Chat のみです。コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルのファイルと、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使ってコードを生成します。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの規格に基づく instruction file も[サポートしています][custom-instructions-support]。

### Instruction file を管理するためのベスト プラクティス

instruction file の作成について詳しく説明するのはこのワークショップの範囲外ですが、サンプル プロジェクトには代表的な方法が含まれています。基本的な方針は次のとおりです。

- `copilot-instructions.md` には、開発内容、プロジェクト構成、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記載する。
- `*.instructions.md` には、単体テスト、Astro コンポーネント、データ レイヤーなどのファイル形式や特定のタスクに対する instructions を記載する。
- 自然な言葉で、明確なガイダンスを書く。コードをどのように書くべきか、または書くべきでないかの例を示す。

AI の使い方に唯一の正解がないのと同じように、instruction file の作り方にも唯一の方法はありません。プロジェクトに最も適した方法を、試行しながら見つけてください。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトで、充実した instruction file をそろえることをお勧めします。このプロジェクトでは、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク用のファイルを確認できます。
>
> Copilot に instruction file を作成してもらうこともできます。画面によって方法が異なります (例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。このワークショップでは、該当するレッスンでその方法を説明します。
>
> テンプレートや出発点を探している場合は、instruction file、カスタム エージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instructions file を確認する

このリポジトリに含まれる instruction file を確認しましょう。中心となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内には **GitHub Actions Workflows** のガイダンスもあります。これらは、Copilot とのあらゆるやりとりに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの instructions があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象を決める glob (リポジトリのルートからの相対パス) を指定しています。たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルに適用されます。
5. このプロジェクトで単体テストを作成するための instructions を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの別の instruction file や、プロジェクト内の既存ファイルへのリンクがあります。大きな instruction セットを小さく再利用可能なファイルに分け、Copilot が参考にできる例を示せます (パスはリポジトリのルートではなく、instruction file からの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc doc comment とファイル コメント ヘッダーのルールを追加します。

## リポジトリ標準を追加する

次に編集するのは、ここで行う唯一の編集です。コード内に TSDoc doc comment とファイル レベルのコメント ヘッダーを置くというプロジェクト全体のルールを追加します。後の演習で issue を割り当てると、cloud agent はこのルールを読み取ります。

編集の前に、作業用のブランチを作成します (cloud agent は issue の対象ブランチから instructions を読み取りますが、ここでは変更をきれいに commit しておきます)。

1. codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` は、Copilot にプロジェクト レベルの情報を提供するファイルです。コーディング標準を記載して、コードの提案を改善しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。コーディング標準が書かれていますが、コード内のドキュメントに関するルールがありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準の直後に次の Markdown 行を追加し、ファイル コメント ヘッダーと TSDoc doc comment の追加を Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ レベルの `.github/copilot-instructions.md` は全体的なガイダンス用で、`*.instructions.md` は言語、ファイル形式、タスクに特化したガイダンス用です。今回追加する doc comment のルールなど、プロジェクト全体の標準はリポジトリ レベルのファイルに記載します。

## instructions の更新を commit、push してマージする

Cloud agent は、issue が対象とするブランチから instruction file を読み込みます。次の演習で issue を Copilot に割り当てると、Copilot は `main` からブランチを作成します。そのため、cloud agent が instructions を利用できるように、変更を `main` にマージする必要があります。

1. ステージングして commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` への pull request を開き、マージします。次の演習で cloud agent に issue を割り当てると、更新された instructions が読み込まれます。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合はブランチの作成を省略して、`main` に直接 commit できます。実際のプロジェクトの進め方に近づけるために、ここではブランチを使っています。

## まとめと次のステップ

Copilot がこのプロジェクトの instruction file からコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。このハーネスの後半で cloud agent が作成する pull request をレビューすると、標準が使われていることを確認できます。

次は、[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot カスタマイズ用の instruction file][instruction-files]
- [カスタム instructions を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 用のより良いカスタム instructions を書く 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
