---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム instructions][previous-lesson] |
|:--|

技術的負債に悩まされていない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能要望など、さまざまな形があります。GitHub Copilot の cloud agent は、コードの更新や機能追加などを自律的に実行できます。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を委任して開発プロセスを加速し、開発者がより大きな課題に集中できるようになります。

このレッスンでは、Copilot cloud agent について次のことを学びます。

- コード生成環境をカスタマイズする。
- 操作が安全に行われるようにする。
- 範囲を明確に定義した Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には対処したい技術的負債があります。最初のサイトを開発した委託先がドキュメントを適切に整備しませんでした。実際、ドキュメントがまったくありません。最初の対応として、アプリケーションのすべての export 関数に TSDoc のドキュメント コメントを追加したいと考えています。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する他のゲームを表示し、閲覧を続けられるようにします。洗練された実装はまだ必要ありません。受け入れテストで UX を試せれば十分です。この作業は現在ブロッカーですが、ほかに優先度の高い Issue があります。

どちらも、優先度が下がりやすいタスクの例です。Copilot cloud agent に割り当てれば、非同期に作業を進めてもらえます。開発者は別のタスクに集中し、後から Copilot の作業をレビューして期待どおりか確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。たとえば、[GitHub Issue を Copilot に割り当て][cloud-agent-start]ます。割り当てられると、Copilot は進行状況を追跡するドラフト プルリクエストを作成し、環境を準備して、タスクに取りかかります。作業中も完了後も Copilot のセッションを確認できます。提案された解決方法のレビュー準備ができると、プルリクエストであなたに通知します。

[cloud-agent-start]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な操作でも、詳しく調べると複雑なことがあります。[Copilot cloud agent に依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階を踏んで学び、試し、必要に応じて調整しましょう。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム instructions

前の演習では、カスタム instructions と、Copilot を導く方法を確認しました。カスタム instructions の演習をすでに終えている場合は、`.github/copilot-instructions.md` が機能することを確認済みです。まだの場合は、ここで簡単に確認しましょう。cloud agent に作業を割り当てる前に、このリポジトリに用意された instruction ファイルを読み取り専用で確認しておくと、後でその影響を見つけやすくなります。

GitHub Web UI または起動済みの Codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript 規約と TSDoc のドキュメント コメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter を確認します。この instructions は `**/*.test.ts` に適用されます。

後のセクションで **Code lacks documentation** Issue を cloud agent に割り当てると、プルリクエストに TSDoc コメント、TypeScript 規約、コメント ヘッダーが反映されます。これらの指針は instruction ファイルに記載されています。後の演習で PR をレビューするときに、改めて確認します。

## Copilot cloud agent の開発環境を設定する

誰がコードを書く場合でも、通常は特定の開発環境やセットアップが必要です。タスクを Copilot に割り当てる場合も同様です。Copilot はソフトウェア エンジニアのように作業します。

Cloud agent は [GitHub Actions][github-actions] を使って作業環境を準備します。`.github/workflows/copilot-setup-steps.yml` に設定した[専用のセットアップ ワークフロー][setup-workflow]を作成すると、作業前に実行するツールや依存関係をカスタマイズできます。ラボの流れを整え、学習しやすくするため、このテンプレートでは事前に設定されています。Copilot が Node.js、プロジェクトの依存関係、E2E テスト用のブラウザー バイナリ、単一の Astro アプリ用に migration と seed を済ませた SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 必要な手順に対して可能な限り低い権限を設定します。Copilot の操作には専用の token が与えられます。
    permissions:
      # たとえば依存関係のインストールのためにセットアップ手順内でリポジトリを clone する場合は、`contents: read` 権限が必要です。セットアップ手順で clone しない場合は、完了後に Copilot が自動的に clone します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリは Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 単一の Astro アプリ向けに、ローカル SQLite データベースを migration して seed を設定します。
      - name: Set up the database
        run: npm run db:setup
```

このファイルは他の GitHub ワークフローと同様ですが、重要な点がいくつかあります。

- `copilot-setup-steps` というジョブが1つあります。このジョブは、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーが設定されています。リポジトリの **Actions** タブから手動でワークフローを実行できます。Copilot に実行を依頼するのを待たずに、ワークフローが成功するか確認できます。

## ドキュメントを追加する

ドキュメントが重要なのは誰もが理解していますが、情報が古かったり、まったくなかったりするプロジェクトは少なくありません。こうした技術的負債は放置されやすく、生産性を低下させ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメントの作成が得意なため、cloud agent に依頼するのに適したタスクです。バックグラウンドで必要なドキュメントを作成します。次の演習で作業をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot の割り当て詳細画面](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。PR が一覧に表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が ToDo リストを作成していることを確認します。

> [!NOTE]
> Copilot の ToDo リストが PR に表示されるまで、数分かかる場合があります。Copilot は環境を作成し、前述のワークフローを実行して、プロジェクトを分析し、問題に取り組む方法を検討しています。

13. リストと、実行予定のタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッションを表示する画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 表示が更新されない場合は、ウィンドウを再読み込みしてください。

16. 実行中のセッションをスクロールして、Copilot の作業を確認します。コードを調べて状態を理解し、方針を考えるために一時停止し、コードを作成する様子を確認できます。

作業には数分かかる場合があります。Copilot cloud agent の主な目的の一つは、非同期でタスクを実行し、他の作業に集中できるようにすることです。この機能を活用するため、もう1つのタスクを cloud agent に割り当ててから、アプリに機能を追加するコード作成に取りかかりましょう。

## ゲーム詳細ページに関連ゲームのセクションを追加する

前述のとおり、GitHub Copilot cloud agent の利点の一つは、作業を分けられることです。デザイン チーム向けに関連ゲームのセクションを追加する作業は長時間かからないかもしれませんが、その時間を別の作業に使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

ほどなくして、Copilot が Issue の最初のコメントに 👀 を表示し、作業中であることを示します。

![Copilot が Issue で目の絵文字を使い、作業中であることを示す画面](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目の依頼にも取り組んでいます。Copilot cloud agent はソフトウェア エンジニアと同じように作業するので、常に監視する必要はありません。完了後にレビューできます。次はカスタム エージェントの作成と使用を確認しましょう。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot cloud agent][copilot-agents]について学びました。cloud agent に Issue を割り当てると、非同期で作業を実行できます。技術的負債への対応、新機能の作成、別のフレームワークからのコード移行などを依頼できます。

次の概念を確認しました。

- コード生成環境をカスタマイズする。
- 操作が安全に行われるようにする。
- 範囲を明確に定義した Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

Cloud agent がバックグラウンドで作業している間に、次はカスタム エージェントの作成と使用に取り組みます。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム instructions にも対応しています。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
