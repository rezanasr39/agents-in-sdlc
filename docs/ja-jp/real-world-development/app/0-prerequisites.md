---
title: "レッスン 0 - 前提条件"
description: "GitHub Copilot app のレッスンに向けて、Tailspin Toys プロジェクト用の Node.js をインストールし、テンプレートからリポジトリの自分用コピーを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

GitHub Copilot app は、Copilot と GitHub の両方を一元的に扱うデスクトップ アプリケーションです。issue や pull request にすばやくアクセスでき、GitHub Copilot を使って開発できます。このワークショップでは、Astro で構築された Tailspin Toys アプリを、GitHub Copilot app を使ってローカルで更新します。始める前に、Node.js がローカルにインストールされていることを確認し、Copilot app をインストールしましょう。

このレッスンでは、次のことを行います。

- プロジェクトのテストをコンピューターで実行できるように Node.js をインストールする。
- テンプレートから Tailspin Toys プロジェクトの自分用コピーを作成する。

## Node.js をインストールする

いくつかのレッスンでは、エージェントに機能を構築させ、Tailspin Toys のテスト スイートをローカルで実行します。そのためには、プロジェクトで必要な唯一のランタイムである **[Node.js][nodejs]** が必要です。現在の **LTS** リリースをインストールしてください。

すべてのプラットフォームで、公式インストーラーを使うのが最も簡単です。

1. オペレーティング システムで、Windows Terminal、macOS のターミナル、または普段使用しているターミナルを開きます。
2. 次のコマンドを実行して、インストールされている Node.js のバージョンを確認します。

    ```shell
    node --version
    npm --version
    ```

3. 両方のコマンドが成功し、Node.js がプロジェクトの README と `package.json` に記載された要件を満たしている場合は、次のセクションに進めます。

> [!TIP]
> Node.js がインストールされていない場合や、更新が必要な場合にのみ、これらの手順を実行してください。

4. [Node.js のダウンロード ページ][node-download]を開きます。
5. お使いのオペレーティング システム用の **LTS** ビルドをダウンロードします。
6. インストーラーを実行し、既定の設定を選択します。Windows では **Add to PATH** を選択したままにしてください。
7. インストール後、新しいターミナル ウィンドウを開きます。
8. 新しいターミナルで次を実行し、インストールを確認します。

    ```bash
    node --version
    npm --version
    ```

9. インストールされた Node.js と npm のバージョンが表示されます。

> [!IMPORTANT]
> Copilot app の agent からも `node --version` と `npm --version` を実行できる必要があります。通常のターミナルで成功しても、アプリから利用できるとは限りません。Node.js のインストールや PATH の変更後は、アプリを完全に終了して再起動してください。セッションでどちらかのコマンドが引き続き失敗する場合は、続行する前に[セッション環境のトラブルシューティング手順][session-environment]を確認します。

> [!IMPORTANT]
> 各 worktree でも、プロジェクトの依存関係と E2E チェック用の Playwright Chromium が必要です。worktree を準備する際は Tailspin Toys リポジトリの README に従い、インストール要求の内容を確認してから承認します。

## ワークショップ用リポジトリをセットアップする

Tailspin Toys プロジェクトの自分用コピーを使います。[テンプレート リポジトリ][template-repository]から作成してください。新しいリポジトリには、ワークショップに必要なファイルがすべて含まれています。アプリをインストールしたときに接続します。

1. 新しいブラウザー ウィンドウで、このワークショップの GitHub リポジトリ `https://github.com/github-samples/tailspin-toys` に移動します。
2. ワークショップ用リポジトリのページで **Use this template** ボタンを選択し、**Create a new repository** を選択して、自分用のコピーを作成します。

    ![ドロップダウンから Create a new repository が選択された Use this template ボタン](../../../_images/app-0-use-template.png)

3. GitHub または Microsoft が主催するイベントでワークショップに参加している場合は、メンターの案内に従います。それ以外の場合は、GitHub Copilot を利用できる組織に新しいリポジトリを作成します。

    ![テンプレートに github-samples/tailspin-toys が設定され、リポジトリ名が入力された Create a new repository フォーム](../../../_images/app-0-create-repository.png)

4. 作成したリポジトリのパス (**organization-or-user-name/repository-name**) をメモしてください。ワークショップ内で後から参照します。

> [!NOTE]
> テンプレートからリポジトリを作成すると、GitHub issue のバックログも自動的に作成されます。ワークショップを通じてこの issue に取り組むため、自分で登録する必要はありません。

ワークショップ テンプレートの新しいコピーを使ってください。リポジトリ instructions、アプリケーション コード、テスト、`quality-checks` skill、既存の canvas 拡張機能が含まれています。ワークショップ中に skill をカスタマイズし、QA agent を作成します。古いコピーを使用する場合は、必要なファイルが含まれていることをファシリテーターに確認してください。

## まとめと次のステップ

準備は完了です。このレッスンでは、次のことを行いました。

- プロジェクトをコンピューターでビルドおよびテストできるように Node.js をインストールした。
- テンプレートから Tailspin Toys リポジトリの自分用コピーを作成した。

次は[GitHub Copilot app をインストールし][next-lesson]、作成したリポジトリを接続して、ワークスペースを確認します。

## リソース

- [Node.js をダウンロードする][node-download]
- [テンプレートからリポジトリを作成する][template-repository]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../1-install-copilot-app/
[nodejs]: https://nodejs.org/
[node-download]: https://nodejs.org/en/download
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[session-environment]: ../3-agent-modes/#issue-からセッションを開始する
