---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの簡単な更新でも、通常は複数のファイルを修正し、テストを実行するなどの作業が必要です。開発者は、関連ファイルを探し、変更を行い、テストを実行して、デバッグし、変更漏れのファイルを見つけ、さらに修正するという作業を繰り返します。

Copilot Agent Mode を使うと、こうした作業を進めやすくなります。

Copilot Agent Mode は、IDE 内でより自律的に作業するように設計されています。開発者と同様に、既存のプロジェクト構成を調べ、必要な更新を行い、テストなどのタスクを実行し、見つかった問題を自動的に修正します。Agent Mode を使って、サイトに新機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けに作られています。Agent mode は IDE 内でタスクを実行し、素早くフィードバックを受けて対話できるようにします。Cloud agent はチーム メンバーのように非同期で作業し、issue と pull request を通じて利用者とやりとりします。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを見つけて、複数のファイルにわたる変更を行う方法。
- GitHub Copilot Agent Mode が UI とデータ レイヤー全体に機能を実装する方法。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、利用者がカテゴリとパブリッシャーで絞り込めるようにします。前の演習では publishers helper を追加しました。次は Copilot Agent Mode を使い、残りのデータ レイヤー、UI、テストの作業を完了します。

## Tailspin Toys Web サイトを実行する

変更を加える前に、Tailspin Toys Web サイトの現在の機能を確認しましょう。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲームを一覧表示し、詳細を確認できます。単一の Astro アプリで、ビルド時に静的 HTML としてページをレンダリングします。ページは frontmatter 内で Drizzle ORM を通じてローカル SQLite データベースを直接参照します。独立したバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータ アクセス helper は `src/lib/` に置き、インタラクティブな機能は標準 DOM API を使った小規模な Astro `<script>` で追加します。

### Web サイトを起動する

`npm run dev` タスクを使うと、単一の Astro 開発サーバーを起動できます。GitHub Codespace で次の手順を実行します。

1. codespace に戻ります。前の演習の後、`main` に戻っているはずです。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、Codespace 内に新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次のような URL を示すメッセージが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くよう促すダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> codespace でターミナルから localhost URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは、Web サーバーを実行している codespace へのプライベート トンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認できます。主なページは次のとおりです。

- **ホーム ページ**: ボードゲームのタイトル、画像、説明を一覧表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリなどの詳細が表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は、各手順に記載します。

Web サイトの初期実装は動作しますが、新しい機能を追加して改善します。まずバックログを確認しましょう。テンプレートからプロジェクトをセットアップすると、issue のバックログが自動的に作成されています。GitHub Copilot に項目を表示してもらいます。

1. Chat ビューの agent ドロップダウンから **Agent** を選択します。**Agent** は自律的に計画を立て、複数のファイルを変更し、ターミナル コマンドを実行してツールを呼び出します。

   ![Chat ビューで agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者は、特定のモデルを推奨しているわけではありません。ワークショップ作成時に Claude Sonnet 4.5 を使用したため、手順にも記載しています。提案されるコードに一貫性を持たせ、学習しやすくすることを目指しています。ただし、LLM の動作は確定的ではないため、ワークショップで示す内容と異なる提案が表示されることがあります。これは通常の動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP コマンドを使用する場合がありますが、タスク自体は完了できるはずです。

3. 次のプロンプトを Copilot に送信して、バックログの issue を確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択し、すべての issue を一覧表示するコマンドを実行します。
5. 生成された issue の一覧を確認します。

Copilot が利用者にとって有益だと考える順に、項目を優先付けしたことを確認できます。

## instruction file を確認する

Copilot にコードを生成させる前に、作業のコンテキストを与える instruction file を確認します。Web サイトへの機能追加方法を説明する [user interface (UI)][ui-instructions] file を使います。

1. codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加のガイダンスを確認します。次の内容が含まれています。
   - アーキテクチャの概要。
   - コンポーネントの設計、テスト容易性、アクセシビリティの原則。
   - さまざまなファイル形式に対する instructions へのリンク。たとえば、次のとおりです。
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> instruction file から、ほかの instruction file やプロジェクト内のファイルを参照できます。パスは instruction file の場所からの相対パスです。これにより、再利用や分割が容易になり、Copilot に参考となる例やテンプレートを示せます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## フィルタリング機能を実装する

フィルタリングを完成させるには、最低でもアプリケーションに次の 3 つの更新が必要です。

- データ レイヤー (`src/lib/`) で残りのフィルタリング ロジックを追加または調整する。
- フィルタリングの動作に対するテストを追加または更新する。
- ゲーム一覧ページを更新し、フィルタリング UI を追加する。

また、すべてのテストを実行し、成功したことを確認してからコードベースにマージする必要があります。Copilot Agent Mode にこれらのタスクを実行してもらいましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択して、instructions file を指定します。

   ![UI instructions file の選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agent ドロップダウンで、引き続き **Agent** が選択されていることを確認します。

   ![Chat ビューで agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルが引き続き **Claude Sonnet 4.5** であることを確認します。
5. バックログ内の関連 issue に基づいて機能を実装するよう、Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関連するファイルを特定する様子を確認します。データ レイヤーの helper、UI、テストを探した後、ファイルを変更し、テストを実行します。

   ![Copilot がプロジェクト ファイルを調べている様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、変更、テストの実行など、複数の作業を行います。タスクやコードベースの複雑さによって、数分かかる場合があります。その間、エディターに **Keep** と **Undo** ボタンが表示されることがあります。Copilot が完了すると、すべての変更に対する **Keep** または **Undo** が表示されます。作業中に選択する必要はありません。

7. Copilot に求められたら **Continue** を選択してテストを実行します。

   ![Copilot Chat ペインにテスト実行の確認ダイアログが表示されたスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりすることがあります。問題ありません。Copilot はタスクを完了し、エラーを検出しなくなるまでコード生成とテストを繰り返します。

   ![Copilot Agent Mode の Chat セッション完了画面を示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新機能を試します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って Tailspin Toys の Web サイトに機能を追加する方法を学びました。次のことを行いました。

- GitHub Copilot Agent Mode で UI とデータ レイヤーに新機能を実装した。
- Copilot Agent Mode でプロジェクトを調べ、関連ファイルを見つけて、複数のファイルにわたる変更を行った。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューした。

次は [Playwright MCP server][next-lesson]を使って機能をテストし、pull request を開きます。

### 追加の演習: ページネーションを実装する

ゲーム一覧が増えるとページネーションが必要になります。この演習で学んだことを使い、Copilot にサイトへのページネーション追加を依頼してみましょう。次の点を検討してください。

- 既存のベスト プラクティスと instruction file に従う。
- ページ サイズを利用者が選択できるようにするか、固定にするかなど、ページネーションの実装方法を考える。
- 希望どおりの実装に必要なガイダンスをプロンプトで Copilot に伝える。
- GitHub Copilot に変更やコンテキストを追加で伝えながら、反復が必要な場合がある。これは Copilot を使う際の通常の流れです。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
