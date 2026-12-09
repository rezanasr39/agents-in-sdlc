---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム instructions][previous-lesson] |
|:--|

技術的負債に悩まされていない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加などのタスクを自律的に実行できます。エージェントの作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。これにより、時間のかかるタスクを任せて開発プロセスを速め、開発者はより大きな課題に集中できます。

Copilot cloud agent を使って、次のことを学びます。

- コード生成環境をカスタマイズする。
- 操作が安全に行われるようにする。
- 範囲が明確な issue の重要性を理解する。
- issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には、解決したい技術的負債があります。サイトの最初のバージョンを開発した契約者は、望ましくない状態でドキュメントを残しました。つまり、ほとんど何もありません。まず、アプリケーション内でエクスポートされているすべての関数に TSDoc doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属するほかのゲームを表示することを希望しています。まだ洗練された実装は必要なく、UX の受け入れテストに使えるものを求めています。この作業は現在ブロッカーですが、より優先度の高い issue がほかにあります。

これらはどちらも、優先度を下げられがちなタスクの例で、Copilot cloud agent に割り当てるのに向いています。Copilot cloud agent に非同期で作業させることで、開発者は別のタスクに集中し、後から戻って作業をレビューし、結果が期待どおりか確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。人間の開発者と作業する場合と同じように、[GitHub issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、複数の方法で依頼できます。割り当てると Copilot は進捗を追跡するドラフト pull request を作成し、環境をセットアップしてタスクに取り組みます。作業中でも完了後でも、Copilot のセッションを詳しく確認できます。提案された解決策のレビュー準備ができると、pull request で通知されます。

## 範囲が明確な指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単そうな作業でも、詳しく見ると複雑な場合があります。[Copilot cloud agent に依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階的に作業し、学び、試し、調整します。生成 AI を利用しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム instructions

これまでの演習ではカスタム instructions と、それが Copilot を導く仕組みを学びました。カスタム instructions の演習をすでに完了していれば、`.github/copilot-instructions.md` が機能することを確認済みです。まだの場合は、この機会に簡単に確認しましょう。Copilot cloud agent に作業を割り当てる前に、リポジトリに含まれる instruction file を読み取り専用で確認して、後から影響を確認できるようにします。

GitHub Web UI で次のファイルを開くか、起動済みの codespace で開きます。

- `.github/copilot-instructions.md` — TypeScript の慣習と TSDoc doc comment に関する要件がある **Code standards** セクションを確認します。
- `.github/instructions/unit-tests.instructions.md` — `**/*.test.ts` に対象を限定する `applyTo` frontmatter を確認します。

次のセクションで **Code lacks documentation** issue を cloud agent に割り当てると、生成された pull request で TSDoc doc comment、TypeScript の慣習、コメント ヘッダーを確認できます。後の演習で PR をレビューするときに、改めて説明します。

## Copilot cloud agent の開発環境をセットアップする

コードの作成では、誰が担当する場合でも、通常は開発環境の用意やスクリプトの実行が必要です。タスクを Copilot に割り当てる場合も同様で、Copilot はソフトウェア エンジニアのように作業します。

Cloud agent は、作業用の環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定する[専用のセットアップ workflow][setup-workflow]を作成すると、Copilot が作業を始める前に必要な開発ツールや依存関係をインストールできます。ラボの流れを簡単にし、学習機会を提供するため、この設定は事前に用意されています。Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、単一 Astro アプリ用にマイグレーションと seed を実行した SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *各手順*に必要な最小限の権限を設定します。Copilot は操作用の独自のトークンを受け取ります。
    permissions:
      # 依存関係のインストールなど、セットアップ手順の一部としてリポジトリを clone する場合は、`contents: read` 権限が必要です。セットアップ手順で clone しない場合は、完了後に Copilot が自動的に実行します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL です)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストでデータを使えるように、ローカル SQLite データベースをマイグレーションして seed します。
      - name: Set up the database
        run: npm run db:setup
```

ほかの GitHub workflow と同様に見えますが、いくつか重要な点があります。

- `copilot-setup-steps` という 1 つの job が含まれています。この job は、Copilot が pull request の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブから手動で workflow を実行できます。Copilot に実行させるのを待たずに workflow の成功を検証できるため便利です。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、多くのプロジェクトでは情報が古かったり、まったくなかったりします。このような技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の受け入れを難しくします。Copilot はドキュメント作成が得意なため、Copilot cloud agent に依頼するのに適した issue です。バックグラウンドで必要なドキュメントを生成してもらい、後の演習で作業を確認します。

1. 新しいブラウザー タブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成された pull request (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のような形式です。一覧に新しい PR がない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が TODO リストを作成したことを確認します。

> [!NOTE]
> Copilot が PR に TODO リストを表示するまで、数分かかる場合があります。Copilot は前述の workflow を実行して環境を作成し、プロジェクトを分析して、問題への最適な取り組み方を判断しています。

13. リストを確認し、Copilot が実行するタスクを確認します。
14. pull request のタイムラインを下にスクロールし、Copilot が issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッション ビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するために、ウィンドウの再読み込みが必要な場合があります。

16. ライブ セッションをスクロールして Copilot の問題解決方法を確認します。コードを調べて状態を理解し、計画を考えて判断を下し、コードを作成する様子を確認できます。

この作業には数分かかるでしょう。Copilot cloud agent の主な目的は、非同期にタスクを実行して利用者がほかの仕事に集中できるようにすることです。この機能を活用するため、もう 1 つのタスクを Copilot cloud agent に割り当て、その間にアプリケーションへ機能を追加するコードを書きます。

## ゲーム詳細ページに関連ゲームのセクションを追加する

GitHub Copilot cloud agent の大きな利点は、作業を分担できることです。デザイン チームのために関連ゲームのセクションを追加するのに長い時間がかからないとしても、その時間を別の作業に使えます。Copilot cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue ダイアログを開きます。
4. 空のテンプレートを使うため、**Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Copilot が issue の最初のコメントに 👀 を表示し、作業中であることを示します。

![issue で作業中を示す目の絵文字を使う Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot cloud agent はソフトウェア エンジニアのように作業するため、ずっと監視する必要はありません。作業が終わったら確認できます。次は、カスタム エージェントの作成と使用を学びます。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]について学びました。cloud agent に issue を割り当て、非同期に作業させることができます。技術的負債の解消、新機能の作成、別のフレームワークからのコード移行などを Copilot に任せられます。

次の概念を学びました。

- コード生成環境をカスタマイズする。
- 操作が安全に行われるようにする。
- 範囲が明確な issue の重要性を理解する。
- issue を Copilot に割り当てる。

Copilot がバックグラウンドで作業している間に、カスタム エージェントの作成と使用に進みます。[Copilot cloud agent では MCP server][cloud-agent-mcp]も使えます。また、前のモジュールで確認したカスタム instructions も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ workflow に関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
