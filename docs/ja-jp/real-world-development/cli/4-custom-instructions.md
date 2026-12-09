---
title: "レッスン 4 - カスタム instructions で Copilot を導く"
description: "リポジトリ instructions を確認し、ドキュメント標準を追加して、フィルタリング コードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを進める必要があるなら、そのガイダンスを Copilot が利用できるようにしましょう。[Instruction file][instruction-files] では、必要なコードだけでなく、その構成方法も説明できます。フィルタリング機能を実装したので、Copilot が使用した instructions を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリ instructions とパス単位で適用される instruction file が、エージェントにどう伝わるかを確認する。
- コーディング標準が守られるように instructions file を更新する。
- instruction file がコードに与える影響を確認する。

## シナリオ

Tailspin Toys には、開発方法に関するガイドラインと要件があります。具体的には、次のとおりです。

- コメントでは、コードの内容を言い換えるのではなく、意図や自明でない判断を説明する。
- `db/` と `src/lib/` のエクスポートされた関数では、`db` 引数を注入できる場合はそれも含め、目的、パラメーター、戻り値を TSDoc/JSDoc で説明する。
- 再利用可能な Astro コンポーネントでは `Props` の契約を文書化し、関連コードの変更時にコメントを最新状態に保つ。
- 既存の書式設定と lint のガイダンスを維持する。

instruction file を使って、Copilot がこれらの慣習に沿ってタスクを実行できるようにします。

## Instruction file

カスタム instructions を設定すると、コーディングのスタイルや希望を Copilot に伝え、より適切な提案やコード スニペットを得られます。好みのコーディング規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体、または特定の種類のファイルに対して instructions を作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に渡される単一の instruction file です。ほとんどのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル形式、タスク向けのガイドラインを提供します。

> [!NOTE]
> 環境によって、ほかの instruction 形式のサポート状況は異なります。形式に依存する前に、[カスタム instructions のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム instructions file を確認する

スターター プロジェクトには、すでに instruction file が含まれています。変更前に内容を確認して、変更の影響を確かめましょう。

1. Codespace に戻ります。
2. Codespaces エディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡単な説明とコーディング ガイダンスを確認します。これらの instructions は、このリポジトリでの Copilot とのすべてのやりとりに適用されます。
4. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの instructions があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、instructions を適用するファイルを決める glob を指定しています。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file やプロジェクト内の既存ファイルへのリンクを確認します。大きな instruction セットを小さく再利用可能なファイルに分け、Copilot が参考にできる例を示せます。

## チームのガイダンスに合わせて instructions file を更新する

既存のファイルは良い出発点ですが、追加すべき標準があります。`.github/copilot-instructions.md` に、生成する TypeScript には TSDoc コメントを追加するというプロジェクト全体のルールを加えましょう。

1. `.github/copilot-instructions.md` で、35 行目付近にある **Code formatting guidance** セクションを探します。
2. 最後の箇条書きとして、次を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリ instructions を読み込みます。更新した instructions を適用するために、フィルタリングの会話を終了して再開します。これにより、機能のコンテキストを保ったまま新しいガイダンスを読み込めます。

1. フィルタリングの会話が開いている場合は、`/exit` を入力して閉じます。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートから `game-filters-cli` ブランチに切り替えて、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   求められた場合はフィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新したガイダンスを適用するよう Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、正確にコードを説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction file からコンテキストを取得する仕組みを確認し、フィルタリング機能に新しい標準を適用しました。具体的には、次のことを行いました。

- リポジトリ instructions とパス単位で適用される instruction file が、エージェントにどう伝わるかを確認した。
- instructions file を更新してコーディング標準を追加した。
- instruction file がコードに与える影響を確認した。

次は、[再利用可能な quality-checks skill をカスタマイズして実行し][next-lesson]、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI にカスタム instructions を追加する][instruction-files]
- [カスタム instructions のサポート][custom-instructions-support]
- [効果的なカスタム instructions を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
