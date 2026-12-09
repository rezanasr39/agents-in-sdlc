---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースを確認し、クイックチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント主導の開発に使うデスクトップ アプリケーションです。GitHub Copilot CLI を基盤とし、GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。自分だけで作業するのではなく、複数のエージェントをそれぞれ独立したワークスペースで並行して動かし、作業を指示したり、繰り返しタスクを自動化したりするワークフロー向けに設計されています。Node.js をインストールし、プロジェクトのコピーを用意したので、次はアプリをインストールしてリポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインする。
- GitHub リポジトリからプロジェクトをアプリに追加する。
- テンプレートから作成されたバックログを含め、ワークスペースを確認する。
- アプリについて学ぶため、簡単なチャットを試す。

## シナリオ

チームは、増え続けるバックログに取り組むために AI agent を導入しています。Copilot app を使うと、issue の選択、エージェントの実行、変更のレビュー、pull request のマージを一か所から指示できます。このレッスンでは、アプリをインストールして接続し、プロジェクトについての会話を始められるようにします。

> [!NOTE]
> 対象となる Copilot プランが必要です。Copilot Free、Copilot Student、または有料プラン (Pro、Pro+、Business、Enterprise) を利用してください。Copilot Business または Copilot Enterprise を使用している場合、管理者は **GitHub Copilot app** ポリシーを有効にしておく必要があります。

## GitHub Copilot app をインストールして設定する

GitHub Copilot app を使うには、まずインストールします。Windows、macOS、Linux 用のバージョンがあります。アプリをインストールして認証し、Tailspin Toys リポジトリを追加しましょう。

1. ブラウザーで [GitHub Copilot app のランディング ページ][download-app]を開きます。
2. 使用中のプラットフォーム用アプリをダウンロードし、ランディング ページの手順に従ってインストールします。
3. インストール後、アプリを開きます。
4. **Sign in to GitHub** を選択し、画面の案内に従って GitHub.com または GHE.com アカウントでサインインします。データ所在地に対応する GitHub Enterprise Cloud を使う場合は、**GitHub Enterprise Cloud** を選択し、求められたら `*.ghe.com` ホスト名を入力します。

   GitHub Enterprise Server を使う場合は、まずクラウド アカウントでオンボーディングを完了します。その後、**Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインイン ガイド][ghes-sign-in]に記載された手順で、ブラウザーからアプリを承認します。

5. オンボーディング中にリポジトリを選択する画面が表示されたら、テンプレートから作成した Tailspin Toys リポジトリを選択します。リポジトリ選択をスキップし、オンボーディング後に追加することもできます。
6. テーマを選ぶよう求められたら選択し、オンボーディングを完了します。
7. サイドバーの **Sessions** の下にリポジトリが表示されることを確認します。すでに一覧にあれば、追加し直す必要はありません。
8. まだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選択します。前提条件のレッスンで記録した所有者とリポジトリ名を使います。
9. サイドバーにリポジトリが表示されることを確認します。ここで使用するレイアウトでは、`tailspin-toys` などのリポジトリ フォルダーが **Sessions** の下にグループ化され、個々のセッションは各リポジトリの下に表示されます。

## ワークスペースを確認する

プロジェクトを接続したら、アプリの使い方を確認しましょう。サイドバーには主に次の領域があります。

- **New** - 新しい Copilot チャット セッションを開始します。
- **Pull requests** - アプリの GitHub ネイティブ統合を通じて pull request を表示します。アプリを離れずに PR の参照や絞り込み、CI 状態の確認、レビューができます。
- **Issues** - issue を表示します。issue の参照や絞り込み、issue からのセッション開始ができます。
- **Automations** — スケジュールまたはオンデマンドで実行する、保存済みの agent タスクです。To-do リスト、定期的なプロジェクトの保守、その他の面倒な作業を任せるのに便利です。まとめでは次のステップとして紹介しますが、ワークショップの追加演習ではありません。
- **Customize** - MCP server、プラグイン、skills などのコンポーネントを使って Copilot app に機能を追加します。Playwright MCP の設定で使用します。
- **Chats** — ブランチや独自のワークスペースを必要としない、質問やブレインストーミングのための軽量な会話です。最初のチャットを始めた後に表示されます。見当たらない場合は **Sessions** の横にある **+** を選び、最初のチャットを始めます。
- **Sessions** — リポジトリ フォルダーと、その agent セッションをまとめます。`tailspin-toys` などのリポジトリ名を選択するとリポジトリ ビューが開き、その下にあるセッションを選択すると会話に戻ります。セッションはそれぞれ独立したワークスペースで動くため、変更が競合せず、複数のセッションを同時に実行できます。星評価を追加するときに、最初のセッションを開始します。

ワークショップを進めながら、ワークスペースをさらに確認していきます。

> [!TIP]
> 迷ったときは Copilot に質問しましょう。操作方法が分からない場合や、何ができるか確認したい場合は Copilot が案内します。

### 登録済みのバックログを確認する

バックログのないプロジェクトはほとんどなく、Tailspin Toys も例外ではありません。テンプレートから作成されたバックログを確認しましょう。

1. サイドバーの **Sessions** の下で、個別のセッションではなく Tailspin Toys のリポジトリ フォルダーを選択します。次に、リポジトリ上部のナビゲーションで **Issues** を選択します。
2. issue 番号を決めつけず、次のタイトルを探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. issue を選択して詳細を読みます。各 issue は agent セッションの開始点にもなります。小さな変更を終えた後、フィルタリング issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧は自動的に絞り込まれ、Copilot app に追加したリポジトリの項目のみ表示されます。ほかのリポジトリの作業項目を確認するには、そのリポジトリをアプリに追加してください。

## クイックチャットを試す

アプリの使い方を覚えるには、アプリ自体について質問するのが効果的です。その用途に適しているのが **quick chat** です。Quick chat ではブランチや worktree を作らずに質問やブレインストーミングができます。セッションを必要としない、すぐに終わる質問に最適です。

1. サイドバーで **Chats** の横にある **+** を選択して、新しいチャットを開きます。**Chats** がまだ表示されていない場合は、**Sessions** の横にある **+** を選択して最初のチャットを始めると、**Chats** が表示されます。
2. アプリのセッションの仕組みについて質問します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで回答を読みます。各セッションがそれぞれ独立した git worktree で実行されるため、変更が競合せずに複数の agent を並行して動かせることが分かります。会話は続けることも、新しいチャットをいつでも始めることもできます。

## まとめと次のステップ

GitHub Copilot app をインストールし、プロジェクトを接続して、ワークスペースを確認しました。次のことを学びました。

- アプリをインストールして GitHub にサインインする。
- GitHub リポジトリからプロジェクトを追加する。
- ワークスペースを確認し、**Issues** で登録済みのバックログを見つける。
- クイックチャットで、その場限りの質問をする。

次は、[最初の agent セッションを開始し][next-lesson]、ゲーム カードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app を使い始める][getting-started]
- [GitHub Copilot app で agent セッションを使う][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
