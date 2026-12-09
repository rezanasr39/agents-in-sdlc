---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または設定し、ブラウザーからフィルタリング機能を調べます。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くことだけが開発ではありません。データや外部サービスを扱い、Copilot が利用できる自動化機能を追加する必要もあります。MCP server を使うと、Copilot CLI に組み込まれていないツールやサービスを提供し、機能を拡張できます。

このレッスンでは、次のことを行います。

- Model Context Protocol (MCP) と Copilot CLI での使われ方を理解する。
- まだ利用可能でなければ Playwright MCP server を追加する。
- エージェントにブラウザーを操作させ、フィルタリング機能を調べる。

## シナリオ

単体テストとエンドツーエンド テストは重要ですが、UI の更新を検証するには、実際に UI を操作する必要があります。Copilot が利用者のように作業中の Web サイトを使えるようにすると、変更が期待どおりに動くか確認するプロセスをさらに自動化できます。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI agent が外部のツールやサービスと通信する方法を提供します。MCP を使うと、AI agent は外部のツールやサービスとリアルタイムにやりとりできます。最新情報にアクセスしたり、利用者の代わりに操作を実行したりできます。

MCP server は、AI agent と外部のツールやサービスをつなぐ橋渡し役です。それぞれの MCP server が、AI agent が利用できる異なるツールやリソースを提供します。

よく使われる MCP server の例を次に示します。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、issue、pull request を管理する API にアクセスできます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化機能を提供します。

ほかにも多くの MCP server があります。GitHub は、エコシステム内での発見と貢献を促進するために [MCP registry][mcp-registry] を運営しています。

> [!CAUTION]
> MCP server は、プロジェクトで使うほかの依存関係と同様に扱ってください。利用する前にソース コードを確認し、公開元を検証して、セキュリティへの影響を検討します。

## Playwright MCP server を追加する

Playwright MCP server がまだ利用できない場合は、Copilot が利用者のように Web サイトを操作できるように追加します。

> [!NOTE]
> Copilot CLI で Playwright MCP がすでに設定されている場合は、セットアップ手順を省略して次のセクションに進んでください。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを入力し、MCP server の追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` と入力し、<kbd>Tab</kbd> を押します。
4. <kbd>Enter</kbd> を押してサーバー タイプとして **STDIO** を選択し、<kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次の内容を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して、新しい MCP server を保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを終了します。

## Playwright を使って Copilot に機能を調べてもらう

これまでは機能が期待どおりに動くことを手動で確認しました。次は、Copilot が利用できる Playwright MCP server を使って、同じことを行います。

1. 次のプロンプトを使い、Playwright MCP server で機能を検証するよう Copilot に依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 通常、Copilot は指示しなくても MCP server を使えるか判断します。利用する server が分かっている場合は、明示してもかまいません。利用するツールが明確になり、結果も一貫しやすくなります。

2. ブラウザーで機能が動作するか確認するために Copilot が実行する手順を確認します。
3. レポートを読み、すべてが期待どおりに動作していることを確認します。

Copilot はサーバーを起動し、Playwright で Web サイトを操作してからサーバーを停止し、結果を報告します。

## まとめと次のステップ

おめでとうございます。Playwright MCP server を使い、Copilot CLI から実際のブラウザーで機能を調べました。次のことを行いました。

- Model Context Protocol (MCP) と Copilot CLI での使われ方を学んだ。
- まだ利用可能でない場合に Playwright MCP server を追加した。
- エージェントにブラウザーを操作させ、フィルタリング機能を調べてもらった。

次は skill とブラウザー ツールを組み合わせた[QA カスタム エージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP server を追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
