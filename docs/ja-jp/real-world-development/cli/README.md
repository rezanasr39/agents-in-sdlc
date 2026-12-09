---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Copilot CLI のモード、カスタマイズ、MCP ツール、pull request の自動化を学びながら、Tailspin Toys に 2 つの変更を実装、検証、リリースします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** を使うと、ターミナルで GitHub Copilot をエージェント型コーディング アシスタントとして利用できます。コードベースを調べ、コードを生成し、コマンドを実行し、外部ツールに接続します。すべてコマンド ラインで完結するため、グラフィカル エディターに切り替えずに作業に集中できます。

このワークショップでは、Tailspin Toys で一連のワークフローに取り組みます。

1. GitHub Codespaces でプロジェクトを準備し、Copilot CLI をインストールして、プロジェクトを確認する。
2. 星評価の小さな変更を行い、ブラウザーで結果を確認して、最初の pull request (PR) を手動でマージする。
3. フィルタリング issue から始め、Plan モードで進め方を決め、Autopilot モードで構築して、Interactive モードでレビューする。
4. リポジトリ instructions を更新し、フィルタリング作業に適用する。
5. 既存の `quality-checks` skill をカスタマイズして、プロジェクトのチェックを実行する。
6. Playwright Model Context Protocol (MCP) server を追加し、ブラウザーでフィルタリングを確認する。
7. QA (品質保証) カスタム エージェントを作成して、要件、カバレッジ、検証の根拠を確認する。
8. フィルタリングの変更全体をレビューし、フィルタリングの PR に Agent Merge を使う。
9. コンテキスト、モデル、共有、省略可能な cloud への委任に使えるスラッシュ コマンドを確認する。

このワークショップでは、星評価と、instructions の更新、skill の更新、QA プロファイル、テストを含むフィルタリングという、2 つの PR を作成します。フィルタリングと品質確認のワークフローでは、1 つの会話とブランチを使います。各ツールを学びながら、これまでの作業を活用できます。

## レッスン

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと codespace を作成する |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証する |
| [2. 星評価を追加する: 小さな改善][ex2] | 最初の変更 | 既存の評価と未評価の場合の表示を追加し、最初の PR をマージする |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | issue から機能を計画し、Autopilot で構築して、Interactive モードでレビューする |
| [4. カスタム instructions で Copilot を導く][ex4] | コンテキスト | instructions を調べて更新し、フィルタリングに適用する |
| [5. quality-checks skill をカスタマイズして使う][ex5] | 繰り返し実行できるチェック | 既存の skill を調べ、レポート形式を変更して実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーによる確認 | CLI で MCP を設定し、フィルタリングの動作を確認する |
| [7. QA agent を作成して使う][ex7] | 要件とカバレッジ | 専門家のプロファイルを作成して選択し、最後に検証の根拠を集める |
| [8. 機能 PR を作成してマージする][ex8] | レビューとマージ | 変更全体をレビューし、PR を作成して Agent Merge を使う |
| [9. GitHub Copilot CLI のスラッシュ コマンド][ex9] | CLI の機能 | コンテキスト、モデル、共有、省略可能な cloud agent への委任を確認する |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、再利用可能なカスタマイズ、関連リソースを確認する |
| [Foundry の導入（任意）][foundry] | ホスト型エージェント | モデルを準備し、カタログの情報に基づいたエージェントをデプロイして Web サイトに接続する |

## 前提条件

ワークショップを始める前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランの GitHub アカウント
- [ ] リポジトリと Codespace を作成する権限
- [ ] ターミナルまたはコマンド ラインの基本的な知識

> [!TIP]
> 有料プランをお持ちでない場合、認定済みの学生は [GitHub Education][student-plan] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、コードレビュー、Copilot CLI の機能が含まれています。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を有効にしていることを確認してください。

## はじめに

**[前提条件から始める →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
