---
title: "演習 5: GitHub Copilot の作業を改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー エクスペリエンスの改善や機能追加を目的に、GitHub Copilot といくつかのタスクに取り組みました。コードにドキュメントを追加し、デザイン チームが反復改善できる関連ゲーム機能を作成し、ハイ コントラストとライト モードの切り替えを含むアクセシビリティ機能を実装するよう依頼しました。コード変更を確認し、必要なら Copilot にフィードバックを伝えて改善してもらいましょう。

### シナリオ

生成 AI を利用しても、ソフトウェア設計や DevOps の基本は変わりません。生成されたコードは必ずレビューし、通常の DevOps プロセスに沿って進めます。ここでは、チーム向けのレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した内容を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は監視なしで非同期にタスクを実行するため、安全を保つためのセキュリティ制約が設けられています。たとえば、次のとおりです。

- Copilot はリポジトリへの読み取りアクセスを持ち、コードを作成するブランチ**だけ**に書き込みできます。
- Cloud agent は GitHub Actions 内で実行され、作業用の独立した一時環境を作成します。
- GitHub Actions workflow の実行には、人による承認が必要です。
- MCP server などの[外部リソースへのアクセスは、デフォルトで制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

最初に、GitHub Copilot cloud agent が作成した、コードにドキュメントを追加する pull request (PR) を確認します。GitHub.com の標準的な PR インターフェイスで作業します。

> [!NOTE]
> PR を開いたときに、ファイアウォールによって GitHub Copilot がブロックされたという警告が表示されることがあります。Copilot は MCP server などの外部リソースへのアクセスがデフォルトで制限されているため、これは**想定どおりの動作**です。必要であれば、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、PR の一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた pull request を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、pull request に **[WIP]** の表示があります。その場合は作業の完了を待ちます。数分かかることがあるため、休憩したり、これまでに学んだことを振り返ったりしてください。

4. pull request の準備ができたら **Files changed** タブを選択して、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新たに追加された TSDoc doc comment や、そのほかのドキュメントを含むコードを確認します。実際の変更は環境によって異なります。

    変更を確認する際は、Exercise 2 の最初に確認したカスタム instruction file による TSDoc doc comment、TypeScript の慣習、コメント ヘッダーを探します。

6. 更新内容をレビューして問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. workflow の承認待ちを示す表示を確認します。
8. 承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェック セクションに workflow が登録されます。問題がなければ、単一の Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

pull request で Copilot と作業することは、一方通行ではありません。チーム メンバーに依頼するときと同じように、pull request やコードへのインライン コメントで Copilot をタグ付けできます。Copilot はコメントを確認し、修正するための別のセッションを開始します。結果は確定的でないため、必ず依頼すべき文面を指定することはできません。依頼できる変更の例を次に示します。

- 各コード ファイルの先頭に、役割を簡単に説明するコメント ヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc doc comment を追加する。
- Astro アプリの構造を説明する README を作成する。

1. ドキュメントに関する変更をコメントで依頼し、ほかの利用者と同様に **@copilot** をタグ付けします。上記の例を使うか、コードベースに追加したいドキュメントを依頼します。
2. **View Session** を選択し、Copilot の作業を確認します。Copilot は更新のために新しいセッションを開始します。
3. **Back to pull request** を選択して、pull request に戻ります。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、pull request に新しい commit が追加されます。
5. **Files changed** タブを選択し、変更をレビューします。

納得できるまで改善を繰り返してください。問題がなければ、PR をドラフトからレビュー可能な状態に変更して `main` ブランチにマージできます。

![PR をレビュー可能な状態に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue に対して、Copilot が作成した PR を確認しましょう。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルが付いた PR を選択します。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 更新内容をレビューして問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. workflow の承認待ちを示す表示を確認します。
7. 承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR のチェック セクションに workflow が登録されます。問題がなければ、単一の Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。
9. **省略可能:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動でテストできます。Codespace に移動してターミナルを開き、Copilot が作成したブランチ名 (例: **copilot/fix-8**) に `<branch-name>` を置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

関連ゲーム機能ができました。ほかの作業と同様に、Copilot cloud agent に更新を依頼して反復できます。たとえば、表示する関連ゲームの数を変更したり、コメント ヘッダーや TSDoc doc comment を追加したりできます。後者を依頼する場合、この機能はカスタム instructions を更新する**前**に割り当てたことを思い出してください。これまでと同様、**Conversation** タブにコメントを追加すると、Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ カスタム エージェントを使って実装した機能をレビューします。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 の mission control で追加を依頼したライト モードの両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、pull request に **[WIP]** の表示があります。その場合は作業の完了を待ちます。数分かかることがあります。

4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 実装を確認し、特に次の点を確認します。
   - モード切替用のトグル UI コンポーネント。
   - 利用者の設定を保持するローカル ストレージの使い方。
   - ハイ コントラスト モードとライト モードの CSS やスタイル変更。
   - アクセシビリティ属性 (ARIA label、キーボード操作など)。
   - モード切り替えを管理する JavaScript/TypeScript コード。

6. 更新内容をレビューして問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. workflow の承認待ちを示す表示を確認します。
8. 承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェック セクションに workflow が登録されます。問題がなければ、単一の Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。
10. **省略可能:** Codespace でこのブランチに切り替えて、アクセシビリティ機能を手動でテストできます。Codespace に移動してターミナルを開き、Copilot が作成したブランチ名に `<branch-name>` を置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    その後、アプリケーションを起動し、ブラウザーでハイ コントラストとライト モードのトグルをテストします。ページを再読み込みしても設定が保持されることを確認します。

アクセシビリティ カスタム エージェントが、アクセシビリティのベスト プラクティスに沿った機能実装を Copilot に促したことが分かります。アクセシビリティ上の問題や改善点があれば、前の PR と同様にコメントで **@copilot** をタグ付けして更新を依頼できます。

## 省略可能な演習 — 委任を続ける

Cloud agent は、実際のバックログ項目を渡して別の作業に集中できるときに効果を発揮します。習慣を身につけるために、リポジトリでいくつかの issue を作成し、Copilot に割り当ててみましょう。次のような案があります。

- ゲーム詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent のハーネスを完了しました。これらのレッスンを通じて、次のことを行いました。

- **このリポジトリに含まれるカスタム instruction file を確認**し、cloud agent の出力に影響することを後から確かめられるようにした。
- **issue を Copilot cloud agent に割り当て**、環境のセットアップ、計画、非同期の実行を確認した。
- アクセシビリティ向けの**カスタム エージェントを作成して使い**、ハイ コントラストとライト モードのトグルを追加した。
- **Copilot agents ページを mission control として使い**、アクセシビリティ セッションを監視し、作業中に指示を追加した。
- **cloud agent の pull request をレビューして改善**し、`@copilot` に変更を依頼して workflow を承認した。

## 振り返りと次のステップ

Cloud agent のハーネスを完了しました。ほかの環境で学んだことを試すには、次のハーネスを確認してください。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE 内で Copilot Chat の agent mode と MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot モード、agent skills、カスタム QA agent、Playwright MCP、Agent Merge、省略可能な `/delegate` による cloud agent への連携を使って、ターミナルからレビュー済みの変更を 2 つリリースします。

自分のリポジトリでは、次のアイデアを試してください。

- リファクタリングやテスト カバレッジの issue を cloud agent に割り当てる。
- 別の分野向けのカスタム エージェントを作成する。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ workflow に関するベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
