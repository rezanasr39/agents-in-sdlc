---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー エクスペリエンスの改善や機能追加に関する 3 つの別々のタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理するには、GitHub.com の[agents ページ][agents-page]など、さまざまなツールを利用できます。この mission control では、pull request (PR) が開かれているすべてのエージェント タスクを確認できます。実行内容を調べたり、進行中のセッションに指示を追加したりできます。

このレッスンでは、次のことを行います。

- agents ページから cloud agent のタスクを監視する。
- 進行中のセッションに追加機能を依頼する。

## シナリオ

ハイ コントラスト モードを作成するようエージェントに割り当てた後、チームはライト モードも追加したいと考えました。サイトのスタイルを更新し、切り替え機能を追加する作業をすでに進めているため、同時に実装するのが合理的です。ハイ コントラスト モードに加えてライト モードも作成するよう、エージェントの作業を調整します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てられたタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインの両方に表示されるタスク一覧を確認します。次のような、Copilot に割り当てたタスクが表示されます。
    - コードベースのドキュメントの更新。
    - ゲーム変更用 API の生成。
    - Web サイトへのハイ コントラスト モードの追加。
3. 実行中のタスクを 1 つ選択し、Copilot が実行したタスクを確認します。次のような内容があります。
    - リポジトリからコードをチェックアウトする。
    - Copilot の作業環境を作成する。
    - MCP server をセットアップする。
    - 割り当てられたタスクを完了するためのさまざまな手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や実行方法によって異なります。

4. 右側に表示される pull request (PR) ペインも確認します。PR と変更されたファイルを確認して、作業を監視できます。

## cloud agent の作業を調整する

アクティブなタスクを確認したので、ハイ コントラスト モードの作業中にライト モードの切り替えも追加するよう Copilot に依頼します。

1. ハイ コントラスト モードを追加するセッションを選択します。Copilot が付けた名前や作業状況によって、タイトルは異なります。

    ![mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セッションを数分間確認し、セットアップが完了して作業が始まったことを示すまで待ちます。次のようなメッセージが表示されたら、作業が始まっています。
3. **作業中のアクティブ セッションに指示を追加**ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![agents ページの cloud agent タスクで、作業中のアクティブ セッションに指示を追加するダイアログを示すスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に取り入れることを確認します。

## Copilot に作業を任せる

Copilot は、更新されたタスクに取り組みます。メッセージを送信した時点で実行していた手順が終わると、新しい依頼が作業に反映されます。

前と同様に完了まで数分かかります。ここで少し休憩して、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot cloud agent のタスクを監視して案内する中心的な場所である Copilot agents ページを確認しました。この mission control では、進行中と完了済みのすべてのタスクを追跡し、実行中の作業をレビューし、進行中のタスクに指示を追加して範囲を調整できます。

次の概念を学びました。

- mission control と agents ページを使って、cloud agent のタスクを監視する。
- 進行中のセッションに依頼を追加し、機能を拡張する。

Copilot がアクセシビリティ機能を完了する間に、[Copilot が作成した pull request を改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業の改善 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
