---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は Copilot CLI を基盤とするデスクトップ アプリケーションで、エージェント主導の開発を1つの集中できるワークスペースで実現します。並列エージェント セッション、切り替え可能なセッション モード、共有 canvas、GitHub issue と pull request のネイティブな管理機能を備えています。**Agent Merge** を使うと、rebase、レビュー フィードバック、継続的インテグレーション (CI) の修正、マージを通じて pull request を進められます。

このワークショップでは、Tailspin Toys で一連のワークフローに取り組みます。

1. プロジェクトを準備し、アプリをインストールしてリポジトリを接続し、ワークスペースと登録済みのバックログを確認する。
2. 星評価の小さな変更を行い、ブラウザーで結果を確認して、最初の pull request (PR) を手動でマージする。
3. フィルタリング issue から始め、**Plan** モードで進め方を決め、**Autopilot** モードで構築して、**Interactive** モードでレビューする。
4. リポジトリ instructions を更新し、フィルタリング作業に適用する。
5. 既存の `quality-checks` skill をカスタマイズして、プロジェクトのチェックを実行する。
6. Playwright Model Context Protocol (MCP) server を追加し、ブラウザーでフィルタリングを確認する。
7. QA (品質保証) カスタム エージェントを作成し、要件、カバレッジ、検証の根拠をレビューする。
8. フィルタリングの変更全体をレビューし、2 つ目の PR に Agent Merge を使う。
9. canvas が利用可能か確認し、Database Explorer を使った後、リポジトリに保存するトリアージ canvas を作成してテストする。必要な機能を利用できない場合は、ブロッカーを記録し、読み取り専用の代替手段を使うか、まとめに進む。

このワークショップでは、星評価と、instructions の更新、skill の更新、QA プロファイル、テストを含むフィルタリングという、2 つの PR を作成します。それぞれ更新済みの `main` から開始します。フィルタリングと品質確認のワークフローでは、1 つのセッション、worktree、ブランチを共有するため、各ツールを学びながら、これまでの作業を活用できます。最後の canvas 演習は同じセッションで行い、PR ワークフローを繰り返すのではなく、共有サーフェスの作成とテストに集中します。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトのコピーを作成する |
| [1. Copilot app をインストールする][ex1] | セットアップ | アプリをインストールし、プロジェクトを接続して、ワークスペースを確認する |
| [2. 星評価を追加する: 小さな改善][ex2] | 最初の変更 | 既存の評価と未評価の場合の表示を追加し、1 つ目の PR をマージする |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | issue から機能を計画し、Autopilot で構築して、Interactive モードでレビューする |
| [4. カスタム instructions で Copilot を導く][ex4] | コンテキスト | instructions を調べて更新し、フィルタリングに適用する |
| [5. quality-checks skill をカスタマイズして使う][ex5] | 繰り返し実行できるチェック | 既存の skill を調べ、レポート形式を変更して実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーによる確認 | Customize から MCP を設定し、フィルタリングの動作を確認する |
| [7. QA agent を作成して使う][ex7] | 要件とカバレッジ | 専門家のプロファイルを作成して選択し、最後に検証の根拠を集める |
| [8. 機能 PR を作成してマージする][ex8] | レビューとマージ | フィルタリング、instructions、skill、QA プロファイル、テストをレビューして、2 つ目の PR に Agent Merge を使う |
| [9. canvas を確認して作成する][ex9] | コラボレーション | Database Explorer を使い、リポジトリに保存するトリアージ canvas を作成してテストする |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、成果物、関連リソースを確認する |

## 前提条件

ワークショップを始める前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランの GitHub アカウント
- [ ] **macOS、Linux、Windows** を実行するコンピューター
- [ ] コンピューターに[インストール済みの Git][install-git]

> [!TIP]
> 有料プランをお持ちでない場合、認定済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、コードレビュー、Copilot CLI の機能が含まれています。どのハーネスもこのプランで完了できます。

> [!NOTE]
> Copilot app は codespace ではなく自分のコンピューターで動作します。[前提条件の演習][ex0]では、アプリをインストールする前に Node.js をインストールし、プロジェクトのコピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使う場合、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。これは Copilot CLI のポリシーとは別です。

## はじめに

**[前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
