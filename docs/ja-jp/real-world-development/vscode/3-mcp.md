---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

agent mode でフィルタリング機能を実装しました。pull request を開く前に、ブラウザーで実際に動くことを確認しましょう。自分でアプリを操作する代わりに、**Playwright MCP server** を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を開きます。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と MCP server が新しいツールで Copilot を拡張する方法を学ぶ。
- Playwright MCP server をワークスペースに追加する。
- Copilot に Playwright MCP server を使わせ、ブラウザーでフィルタリング機能を手動テストする。
- ブランチを公開してフィルタリング作業の pull request を開く。

## Model Context Protocol (MCP) とは

agent mode は、エディターの外部にアクセスできると、より多くの作業をこなせます。Copilot がそれを可能にする方法が Model Context Protocol (MCP) です。エージェントが外部のツールやサービスと通信するための標準です。

![agent mode の内部構造と、コンテキスト、LLM、MCP server や VS Code 拡張機能が提供するツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI agent が外部のツールやサービスと通信する方法を提供します。MCP を使うと、AI agent は外部のツールやサービスとリアルタイムにやりとりできます。最新情報 (resources) にアクセスしたり、利用者の代わりに操作 (tools) を実行したりできます。

MCP server は、AI agent と外部のツールやサービスの間を橋渡しします。MCP server は、AI agent と外部ツール (既存の API や NPM パッケージなどのローカル ツール) 間の通信を管理します。それぞれの MCP server が、AI agent が利用できる異なるツールやリソースを提供します。

よく使われる MCP server の例を次に示します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API にアクセスできます。AI agent が新しいリポジトリを作成したり、既存のリポジトリを更新したり、issue や pull request を管理したりできます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を提供します。AI agent が Web ページに移動したり、フォームに入力したり、ボタンを選択したりできます。

ほかにも多くの MCP server があり、さまざまなツールやリソースを利用できます。GitHub は、エコシステム内での発見と貢献を促進するために [MCP registry](https://github.com/mcp) を運営しています。

> [!CAUTION]
> セキュリティの観点から、MCP server はプロジェクトで使うほかの依存関係と同様に扱ってください。利用する前にソース コードをよく確認し、公開元を検証して、セキュリティへの影響を検討します。信頼できる MCP server のみを使用し、機密リソースや操作へのアクセスを付与する際は注意してください。

## MCP の設定を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースに利用可能な MCP server を設定します。

1. codespace で `.vscode/mcp.json` を開きます。
2. 次のように、`github` server がすでに設定されています。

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

`github` エントリはプロジェクト テンプレートに含まれているため、前の演習では Copilot がバックログの issue を読み取れました。[リモート GitHub MCP server][remote-github-mcp-server]を使用するため、ローカルへのインストールは不要です。VS Code は HTTP 経由で接続し、Copilot が最初にツールを使うときに GitHub で認証します。

## Playwright MCP server を追加する

次は 2 つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] を使うと、Copilot が操作できるブラウザーを利用できます。これを使って機能をテストします。

1. `.vscode/mcp.json` で `github` と並べて `playwright` エントリを追加し、ファイルが次のようになるようにします。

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

リモート server の `github` とは異なり、`playwright` はローカル server です。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` フラグを指定すると、ブラウザー ウィンドウを表示せずに Playwright を実行できます。codespace にはブラウザーを表示するデスクトップがないため、この設定が必要です。

> [!NOTE]
> Tailspin Toys プロジェクトはエンドツーエンド テストにすでに Playwright を使っているため、必要なブラウザーは通常インストール済みです。Copilot がブラウザーがないと報告した場合は、`npx playwright install chromium` を実行して再試行するよう依頼します。

## server を起動して信頼する

VS Code は必要に応じて MCP server を起動します。Copilot が初めて server のツールを必要としたときに server を起動し、信頼するかどうかを尋ねます。

1. `.vscode/mcp.json` で `playwright` エントリの上に **Start** 操作が表示されます。選択して server を起動し、設定が正しいことを確認します。
2. VS Code で server を信頼するかどうかを尋ねられた場合は、設定を確認して、信頼して起動します。

手動で起動する必要はありません。省略した場合は、次の手順で Copilot がツールを初めて必要としたときに、VS Code が server を起動して信頼の確認を求めます。

## フィルタリング機能をテストする

[Playwright MCP server][playwright-mcp-server] を使うと、Copilot が実際のブラウザーを操作できます。利用者がアプリを操作して変更を確認する代わりに、エージェントがページを開き、移動し、フィルターを適用し、結果を読み取り、確認した内容を要約できます。会話を続けながら機能の動作を確認する手軽な方法です。

Playwright MCP server はスクリーンショットではなく、ページの[アクセシビリティ ツリー][playwright-mcp-server]を使います。そのため、エージェントは支援技術と同様に、ラベル付きの構造化された要素 (ボタン、リンク、リスト項目など) を処理できます。簡単な機能確認が、アクセシビリティの基本的なチェックにもなります。

server を接続し、アプリを起動したら、次のプロンプトを Copilot に送信してフィルタリング機能を確認します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server 経由でブラウザーを起動し、各手順を実行して結果を報告します。issue の受け入れ基準に照らして報告を確認してください。問題があれば、pull request を開く前に追加の質問をするか、コードの修正を依頼します。

> [!NOTE]
> このテストには、`http://localhost:4321` でアプリが起動している必要があります。開発サーバーを停止した場合は、プロンプトを送る前に再起動します。Copilot が Playwright MCP server を初めて使うときに、ブラウザーをダウンロードする場合があります。ブラウザーがないと報告されたら、`npx playwright install chromium` を実行して再試行するよう依頼します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開して pull request を作成する

機能が動作することを確認したので、チームがレビューできる pull request (PR) を作成します。最初に `filtering-vscode` ブランチを公開します。

1. codespace で **Source Control** パネルに移動し、Copilot が変更した内容を確認します。
2. **+** アイコンを選択して変更をステージングします。
3. **Sparkle** ボタンを使って commit メッセージを作成します。

   ![Copilot が変更した内容を示す Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリに push します。

## pull request を作成する

github.com や GitHub コマンド ライン インターフェイス (CLI) など、複数の方法で pull request を作成できます。ここでは GitHub Copilot に PR を作成してもらいましょう。関連する issue を探し、PR と関連付けられます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. GitHub のツールを使えるように、agent ドロップダウンで **Agent** が選択されていることを確認します。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、Copilot が情報を取得して操作を実行できるようにします。初めて GitHub ツールを使用するときに GitHub への認証を求められることがあります。案内に従ってください。
5. Copilot が issue を検索し、該当するものを見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択して pull request をレビューします。ただし、まだ**マージしないでください**。

## まとめと次のステップ

おめでとうございます。この演習では次のことを行いました。

- Model Context Protocol (MCP) と MCP server が新しいツールで Copilot を拡張する方法を学んだ。
- Playwright MCP server をワークスペースに追加した。
- Copilot に Playwright MCP server を使わせ、出荷前にブラウザーでフィルタリング機能を手動テストした。
- ブランチを公開し、フィルタリング作業の pull request を開いた。

MCP server を使って機能をテストしましたが、Copilot を拡張する方法は MCP だけではありません。次は、アクセシビリティの確認など、範囲を絞ったタスクを効率化する[カスタム エージェントを作成します][next-lesson]。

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
