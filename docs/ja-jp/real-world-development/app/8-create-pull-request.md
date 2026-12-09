---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルタリング、instructions、skill の更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルタリングの実装、instructions の更新、skill の更新、品質保証 (QA) プロファイル、テストが、1 つのブランチに保存されています。これらをまとめてレビューし、pull request を開きましょう。星評価の pull request (PR) は自分でマージしましたが、今回は **Agent Merge** にプロセスを任せます。

> [!NOTE]
> 通常は機能、instructions の更新、skill の更新、QA agent を複数の PR に分けます。ワークショップを簡潔にするため、フィルタリングと品質確認の作業は同じセッションとブランチで進め、この PR にまとめました。

このレッスンでは、次のことを行います。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学ぶ。
- 機能の PR 全体と検証の根拠を確認する。
- レビュー後に限って Agent Merge を許可し、PR がマージされたことを確認する。

## シナリオ

フィルタリング機能の作業を通じて、Copilot と計画、実装、検証に取り組みました。Tailspin Toys は、マージの許可を開発者が管理しながら、残りの PR 作業を自動化したいと考えています。

## Agent Merge について

**Agent Merge** は、GitHub Copilot app で pull request をマージするために必要な残りの作業を自動化します。有効にすると、アプリのセッションは pull request を読み取り、失敗した継続的インテグレーション (CI) チェックの修正、レビュー コメントへの対応、必要な場合の rebase など、マージを妨げている問題を解決します。その後、GitHub で許可され次第マージします。バックグラウンドで実行され、アプリを再起動しても継続し、pull request がマージされると自動的に停止します。

これまでは自分で **Merge pull request** を選択しました。Agent Merge にその役割を任せることもできますが、コードの編集とマージには明示的な許可が必要です。許可を付与する前に、実行可能な操作と作業内容を確認してください。

## Agent Merge を使って PR を管理する

コードの作成とレビューが完了したので、Agent Merge に PR のプロセスを管理させましょう。

1. agent picker で **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択してプロセスを開始します。ドロップダウンの項目を選んだだけでは開始されません。

Agent Merge のプロセスが始まります。次の作業を行います。

- タイトルと説明を付けて pull request を作成する。
- issue からセッションを開始した場合は、説明本文で関連する issue を参照する。
- ターゲット ブランチに対して rebase を行うか、マージ競合に対処する。
- CI を監視し、すべてのチェックが成功するようにする。
- 他の開発者や Copilot code review からのフィードバックを監視し、コメントを解決する変更を加える。
- 必要に応じて、すべてが成功したら PR を自動的にマージする。

すべてのチェックが成功したら、Agent Merge に PR もマージさせます。

5. マージを許可する前に、PR の diff と検証の根拠をレビューします。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** の横にチェックが付いていることを確認します。
8. エージェントに明示的にマージを依頼します。

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 進捗を確認し、報告されたブロッカーに対応します。続行する前に、agent が有効であることや処理中であることだけでなく、PR の状態が **Merged** になっていることを確認します。

> [!IMPORTANT]
> Agent Merge は、リポジトリ保護や権限の不足を回避しません。続行する前に、それらのブロッカーを解消してください。

## まとめと次のステップ

コードの生成、テストと検証、pull request の処理など、開発プロセスの一部を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学んだ。
- 機能の PR 全体と検証の根拠を確認した。
- レビュー後に Agent Merge を許可し、PR がマージされたことを確認した。

次は[既存の canvas を使用し、トリアージ canvas を作成して][next-lesson]、エージェントと一緒に作業を調べ、計画し、視覚化する方法を学びます。

## リソース

- [GitHub Copilot app で issue と pull request を管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
