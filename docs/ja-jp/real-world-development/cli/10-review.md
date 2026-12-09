---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つの pull request、再利用可能なカスタマイズ、関連リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローで GitHub Copilot CLI を使いました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを確認し、登録済みのフィルタリング issue を見つけた。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初の pull request (PR) を手動でマージした。
- フィルタリング issue から始め、Plan モードで進め方を決め、Autopilot モードで構築して、Interactive モードでレビューした。
- カスタム instructions でエージェントを導き、既存の `quality-checks` skill をカスタマイズして、単体テスト、lint、型チェックを実行した。
- Playwright Model Context Protocol (MCP) server を追加し、実際のブラウザーでフィルタリングを確認した。
- 品質保証 (QA) カスタム エージェントを作成して選択し、要件、カバレッジ、skill の結果、ブラウザーで確認した根拠を評価した。
- フィルタリングの変更全体をレビューし、その PR に Agent Merge を許可した。
- コンテキスト、モデル、共有、省略可能な cloud への委任に使えるスラッシュ コマンドを確認した。

## リリースしたもの

このワークショップには、それぞれ更新済みの `main` から作成する別々のブランチで、2 つの PR の節目があります。

1. **星評価:** 既存の `starRating` と、評価がない場合の状態をゲーム カードに表示します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、instructions を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルと関連テストを作成します。

フィルタリングの計画から PR の作成まで、同じ会話とブランチを使いました。作業を簡略化するため、1 つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分でのブラウザー確認、MCP を使った Copilot のブラウザー操作という、複数の方法でコードを確認しました。`quality-checks` skill は単体テスト、lint、型チェックを実行し、新しい形式で報告しました。QA は PR の前に、それらの結果と要件、テスト カバレッジのレビューをまとめました。

追加するテストは、実際の不足を補うものであるべきです。QA を実行した結果、新しいテストが不要と判断される場合もあります。変更後は、コードと根拠をレビューし、影響を受けた検証を再実行してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが、作業結果に影響します。このワークショップでは、instructions を更新し、skill をカスタマイズし、QA プロファイルを作成し、MCP server を設定しました。会話をまたいでこれらのカスタマイズを再利用し、チームのニーズに合わせて調整してください。instructions は標準を設定し、skills は繰り返し可能なタスクを記述し、カスタム エージェントは専門的な役割を定義し、MCP server は外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選びます。**Plan** は実装前に方法を検討するとき、**Interactive** は変更に集中して対話しながら作業するとき、**Autopilot** は範囲が明確なタスクを実行するときに使います。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

ツールやインフラと同じくらい、コンテキストも重要です。何を、なぜ、どのように作りたいのかを明確に伝えることで、結果は大きく変わります。

## さらに試す

主要なワークフローを学びました。Copilot CLI には、ほかにも確認する価値のある機能があります。

- `/review` でコードレビュー エージェントに変更を分析してもらう。
- `/rubber-duck` で問題を相談し、別の視点を得る。
- `/fleet` で独立したサブタスクを並行して処理する。
- `/worktree` で別のタスクを分離する。
- `/delegate` で Copilot cloud agent にタスクを送る。

## 次のステップ

どのツールも、使い続けることが上達への近道です。プロダクション コード、趣味のコード、何年も作ろうと思っていた小さなアプリなどで活用してください。チームと学びを共有し、互いに学びましょう。そして、ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys をさらに拡張するには、省略可能な[Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
