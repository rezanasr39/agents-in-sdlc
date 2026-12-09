---
title: "レッスン 7 - QA agent を作成して使う"
description: "issue の要件、quality-checks skill、Playwright MCP を組み合わせた QA カスタム エージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill を使って自動チェックを実行し、Playwright MCP でブラウザーからフィルタリングの動作を確認しました。次は、明確な QA プロセスを定義したカスタム エージェントに、これらの機能をまとめます。

このレッスンでは、次のことを行います。

- カスタム エージェントが instructions、skills、MCP tools と連携する方法を確認する。
- 再利用可能な品質保証プロファイルを作成し、内容を確認する。
- QA agent を選択し、フィルタリング issue に照らして調査結果をレビューする。

## シナリオ

Tailspin Toys は pull request (PR) を作成する前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザーでの動作を一貫して確認したいと考えています。カスタム エージェントを使って QA プロセスをまとめ、再利用可能なレポートを作成できます。

## カスタム エージェントとは

カスタム エージェントは、Markdown プロファイルで定義する Copilot の特化版です。プロファイルには、エージェントの目的、instructions、利用可能なツールを記述します。このワークショップでは、`.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

これまでに使用したカスタマイズには、それぞれ異なる役割があります。リポジトリ instructions はチーム標準を説明し、`quality-checks` skill は繰り返し実行できるチェックをまとめ、Playwright MCP はブラウザー ツールを提供します。QA プロファイルは、それらをどのように使って要件を評価し、結果を報告するかを Copilot に伝えます。既存の機能を置き換えたり、別の会話を必要としたりはしません。

## QA プロファイルを作成する

機能の PR を開く前に、再利用できる QA プロファイルを Copilot に作成してもらいます。プロファイルには、QA が実行するチェックと、その作業上の制約を定義します。

1. Codespace に戻り、フィルタリングの会話が Interactive モードであることを確認します。
2. デフォルト エージェントに、新しいカスタム エージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使う前に、Copilot が意図した QA の流れと制約を反映したことを確認します。これにより、検証だけを依頼したのに不完全なエージェントや範囲の広すぎるエージェントが機能を変更するのを防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は任意ですが、含めるとエージェントの表示名を分かりやすくできます。
3. プロファイルの instructions を読み、QA が要件を起点として、リポジトリ instructions に従い、`quality-checks` skill を実行し、Playwright MCP を使うことを確認します。
4. QA が根拠とともに結果を報告し、実装コードの変更前に確認を求め、変更を commit したり pull request を開いたりしないことを確認します。
5. これらの責務や制約が欠けている場合は、続行する前にデフォルト エージェントに修正を依頼します。

## issue に対して QA を実行する

Copilot CLI は、会話の開始時にプロジェクト エージェントを読み込みます。プロファイルを作成した後、同じフィルタリングの会話を再開して QA を選択します。これにより、issue と計画時の決定を引き続き参照できます。

1. 次のプロンプトを使ってエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成したばかりのエージェントが利用可能なエージェントの一覧に表示されないことがあります。その場合でも、上記のコマンドで有効にできます。

2. 次のプロンプトで、QA agent に機能のレビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業を進める様子を確認します。
4. 完了したら、レポートを確認します。

## まとめと次のステップ

再利用可能な専門的役割を追加し、その作業をレビューしました。このレッスンでは、次のことを行いました。

- カスタム エージェントが instructions、skills、MCP tools と連携する方法を確認した。
- 再利用可能な品質保証プロファイルを作成し、内容を確認した。
- QA agent を選択し、フィルタリング issue に照らして調査結果をレビューした。

実装、skill の更新、QA プロファイル、テスト、検証レポートが揃いました。次は、それらを[機能 PR にまとめ、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用のカスタム エージェントを作成する][create-agents]
- [カスタム エージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
