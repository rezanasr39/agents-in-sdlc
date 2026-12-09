---
title: "演習 1 - カスタム instructions (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを進める必要がある場合や、Copilot に伝えておくべき背景情報がある場合は、そのコンテキストを利用できるようにしましょう。Copilot に特定のコンテキストを共有する方法はいくつかあります。その中でも重要なのが、コード生成のガイダンスを提供する [instruction file][instruction-files] です。

この演習では、次のことを行います。

- リポジトリのカスタム instructions と、パス単位で適用される instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる方法を確認する。
- 現在の instructions のまま、フィルタリングに使う最初のデータ部分 (publishers helper) を生成する。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用される新しい標準を追加する。
- 同じプロンプトを再実行し、生成コードが新しい標準を取り入れる様子を確認する。
- instructions の更新とフィルタリング部分を `main` に commit し、次の演習で新しいガイダンスを利用できるようにする。

> [!CAUTION]
> 生成コードが、設定した標準の一部に従わない場合があります。Copilot の動作は確定的ではありません。この演習では、出力を一字一句同じにするのではなく、instructions を更新した後の動作の変化を確認します。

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

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に渡される単一の instruction file です。Copilot へのリクエストの大半に関係するプロジェクト レベルの情報を記載します。使用技術、開発内容の概要、ベスト プラクティス、全体的なガイダンスなどです。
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

## 変更用のブランチを作成する

ここでは、変更用のブランチを作成するベスト プラクティスに従います。

1. 前の演習で使った codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instructions の更新前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は、各手順に記載します。

カスタム instructions の影響を確認するため、まず現在の instruction file のままプロンプトを送信します。その後、instruction file を更新して同じプロンプトを再度実行し、違いを確認します。

1. 前の演習のエディター タブをすべて閉じ、Copilot に必要なコンテキストだけを残します。
2. `src/lib/publishers.ts` を開き、helper の保存場所を Copilot に伝えます。
3. Chat ビューの agent ドロップダウンから **Agent** を選び、Copilot がファイルを変更できるようにします。

   ![Chat ビューで agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べて、helper とテストなどの関連ファイルを変更します。
6. 生成された helper が型付き関数で、最初の引数として `db` クライアントを受け取り、型付きの publisher 配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤーの慣習によるものです。
7. 生成されたコードに TSDoc doc comment とファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合でも問題ありません。instructions を更新した後に動作の一貫性が改善されることがこの演習の要点です。

## リポジトリ標準を追加する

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
> 前のレッスンで確認したように、instruction file はリポジトリ レベルの `.github/copilot-instructions.md` に全体的なガイダンスを記載する方法と、`*.instructions.md` に言語、ファイル形式、タスクに特化したガイダンスを記載する方法があります。今回追加する doc comment のルールなど、プロジェクト全体の標準はリポジトリ レベルのファイルに記載します。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` を再度開き、Copilot が適切なファイルに集中できるようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 今度は、ファイルの先頭に次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 生成された関数に次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot に新しいプロジェクト標準を教え、次の演習で使うコードに適用しました。

## instructions とブランチを commit して push する

instruction file もほかのファイルと同じように、ソース管理で管理します。変更を commit してブランチをリポジトリに push しましょう。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナル ウィンドウを開きます。
2. ターミナルで `git status` を実行し、instructions と helper の変更が含まれていることを確認します。

   ```bash
   git status
   ```

3. ターミナルから instructions の更新と helper の変更 (および Copilot が関連して変更したすべてのファイル) をステージングして commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の関連変更 (テストなど) が表示される場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## pull request を作成してマージする

ブランチを push したので、バックログのドキュメント標準に関する issue と関連付けた pull request を作成します。手動で行う代わりに、Copilot に issue を探してもらい、PR で issue をクローズしてから、マージを依頼します。

> [!NOTE]
> この演習では初めて Copilot に GitHub 上の操作を依頼します。プロジェクト テンプレートには GitHub のツールがあらかじめ設定されているため、追加のセットアップは不要です。Copilot が初めてツールを使うときに、VS Code で GitHub へのサインインを求められることがあります。案内に従ってください。後の演習では、この接続の仕組み (Model Context Protocol) について学びます。

1. codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. instructions file の更新に関する issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。PR には instructions の更新と、今後のフィルタリング作業に備えて追加した publishers helper の土台の両方を記載します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot は issue を探して PR を作成します。
5. Copilot に代わって GitHub 操作を実行する許可を求められたら、コマンドを確認して、適切な場合に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトを使ってマージし、ブランチを `main` に戻すよう Copilot に依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot に GitHub 操作やシェル コマンドの実行を許可するよう求められた場合は、コマンドを確認して、適切な場合に **Allow** を選択します。

GitHub Copilot のサポートを受けて、pull request を作成してマージできました。

## まとめと次のステップ

Copilot がこのプロジェクトの instruction file からコンテキストを取得する方法を確認し、VS Code の Copilot Chat を使って次のことを行いました。

- 既存の instructions のままコード生成プロンプトを送信し、Copilot の出力を確認した。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用される新しい標準を追加した。
- 同じプロンプトを再実行し、生成されたコードが新しい標準を取り入れる様子を確認した。
- instructions の更新と helper の土台を `main` に commit し、次の演習で使えるようにした。

次は、[agent mode][next-lesson]を使って、Copilot にコードベース全体へ新機能を追加させます。

## リソース

- [GitHub Copilot カスタマイズ用の instruction file][instruction-files]
- [カスタム instructions を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 用のより良いカスタム instructions を書く 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム instructions][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
