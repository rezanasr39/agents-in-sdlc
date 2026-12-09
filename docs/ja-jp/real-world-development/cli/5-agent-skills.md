---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を調べ、レポート形式をカスタマイズし、フィルタリングを検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことだけが開発ではありません。手動でコードの動作を確認し、instruction file を使って標準に従うようにしました。では、テストや lint、継続的インテグレーション (CI) のほかの部分はどうでしょうか。

このようなタスクには、**agent skill** が適しています。skill は Copilot がこれらの作業を適切に実行する方法を理解するために役立ちます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認する。
- 結果の形式をカスタマイズする。
- skill を再読み込みして実行する。

## シナリオ

Tailspin Toys では、単体テスト、lint、型チェックに `quality-checks` skill を使います。チームは結果を読みやすくするため、レポートを改善したいと考えています。

## Instructions、スクリプト、リソース

Agent skill は、再利用可能なタスクの instructions、実行可能なスクリプト、補助リソースをまとめたもので、エージェントが必要に応じて読み込みます。基本的には、skill 名が付いたフォルダーと、その中の Markdown ファイル `SKILL.md` で構成されます。Markdown には、skill の名前と説明を定義する frontmatter、その機能の概要、呼び出すタイミングに関するガイダンスが含まれます。呼び出されたときに使うスクリプトやリソースを、サブフォルダーに置くこともできます。

> [!NOTE]
> skill に追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトにあるコマンドを使うため、`SKILL.md` のみで構成されています。

skill は、チームで共有して再利用できるようにプロジェクトの `.github/skills` フォルダーに置くか、ユーザーの skill フォルダー `~/.copilot/skills` に置けます。

## skill を確認する

単体テスト、lint、型チェックを実行するために、Tailspin Toys チームが作成した `quality-checks` skill を確認します。

1. Codespace に戻ります。Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭の `name` と `description` を読みます。description によって、Copilot が skill を呼び出すタイミングを理解できます。
3. instructions を読み、テストと lint の作業をどのように進めるよう Copilot を導いているか確認します。
4. まだ **Results output formatting** セクションがないことを確認します。

## 変更前に skill を実行する

Copilot CLI では、skill を直接呼び出すか、自然言語で依頼できます。3 つのチェックを実行するよう Copilot に依頼します。

1. Interactive モードのフィルタリング会話に戻ります。
2. 次のプロンプトを使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

実行した内容、成功したかどうか、ツールから報告された内容を示すレポートに改善しましょう。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新した skill を実行する

変更を加えたので、Copilot CLI が skill をどのように再読み込みするか確認します。会話を再起動せずに、編集した skill を再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 前とまったく同じプロンプトを使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして使用しました。このレッスンでは、次のことを行いました。

- 単体テスト、lint、型チェック用の `quality-checks` skill を確認した。
- 結果の形式をカスタマイズした。
- skill を再読み込みして実行した。

この変更は機能 PR に含めます。次は、[Playwright MCP server][next-lesson]を使って Copilot がサイトを直接操作できるようにします。

## skill の例

コミュニティの以下の例は参考資料です。追加の作業ではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューション ワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図とバンドルされたエクスポート スクリプト: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
