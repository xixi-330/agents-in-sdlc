---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、workspace を確認し、簡単なチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント駆動の開発に使うデスクトップ アプリです。GitHub Copilot CLI を基盤とし、GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。複数のエージェントを並行して操作し、それぞれ独立した workspace で作業させるワークフローを想定しています。自分ですべての作業を行う代わりに、繰り返し作業を自動化できます。Node.js のインストールとプロジェクトの準備ができたので、次はアプリをインストールしてリポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub リポジトリからプロジェクトをアプリに追加します。
- テンプレートから用意されたバックログなど、workspace の使い方を確認します。
- 簡単なチャットを試し、アプリについて学びます。

## シナリオ

チームでは、増え続けるバックログに取り組むために AI エージェントを使い始めています。Copilot app を使うと、Issue の選択、エージェントの実行、変更のレビュー、プルリクエストのマージなどを一か所から管理できます。このレッスンでアプリをインストールして接続し、プロジェクトについての会話を始める方法を学びます。

> [!NOTE]
> 対応する Copilot プランが必要です。Copilot Free、Copilot Student、または有料プラン (Pro、Pro+、Business、Enterprise) を利用できます。Copilot Business または Copilot Enterprise の場合、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。

## GitHub Copilot app をインストールして設定する

まず GitHub Copilot app をインストールします。Windows、macOS、Linux 版があります。アプリをインストールして認証し、Tailspin Toys リポジトリを追加しましょう。

1. ブラウザーで [GitHub Copilot app のランディング ページ][download-app]を開きます。
2. 使用するプラットフォーム向けのアプリをダウンロードし、ランディング ページの手順に従ってインストールします。
3. インストール後、アプリを開きます。
4. **Sign in to GitHub** を選択し、GitHub.com または GHE.com アカウントでサインインします。データ所在地を指定した GitHub Enterprise Cloud を使う場合は、**GitHub Enterprise Cloud** を選び、求められたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を使う場合は、まずクラウド アカウントでオンボーディングを完了します。その後、**Settings** を開き、**Accounts**、**Add account** の順に選んで **GitHub Enterprise Server** を選択します。[Enterprise Server のサインイン ガイド][ghes-sign-in]に記載された手順に従い、ブラウザーでアプリを認証します。

5. オンボーディングでリポジトリを選択する画面が表示された場合は、テンプレートから作成した Tailspin Toys リポジトリを選択します。選択を省略して、オンボーディング後にプロジェクトを追加することもできます。
6. テーマを選ぶよう求められたら選択し、オンボーディングを完了します。
7. サイドバーの **Sessions** にリポジトリが表示されていることを確認します。すでに表示されている場合は、再度追加する必要はありません。
8. リポジトリがまだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選択します。前提条件のレッスンで記録した Owner とリポジトリ名を使います。
9. リポジトリがサイドバーに表示されていることを確認します。ここで使うレイアウトでは、`tailspin-toys` などのリポジトリ フォルダーが **Sessions** の下にグループ化され、各リポジトリの下に個別のセッションが表示されます。

## Workspace の使い方を確認する

プロジェクトを接続したら、アプリの使い方を確認しましょう。サイドバーには次の領域があります。

- **New** — 新しい Copilot チャット セッションを開始します。
- **Pull requests** — GitHub とのネイティブ統合を使って、プルリクエストの一覧やフィルター、CI の状態確認、レビューを行えます。アプリを離れる必要はありません。
- **Issues** — Issue の一覧やフィルター、Issue からのセッション開始を行えます。
- **Automations** — スケジュールまたはオンデマンドで実行する、保存済みのエージェント タスクです。ToDo リストの管理や定期的な保守など、手間のかかる作業を任せるのに便利です。ワークショップでは別の演習ではなく、まとめで次のステップとして紹介します。
- **Customize** — MCP サーバー、プラグイン、skills などのコンポーネントを追加して Copilot app の機能を拡張します。ここで Playwright MCP を設定します。
- **Chats** — 独自のブランチや workspace を必要としない、質問やアイデア出し向けの軽い会話です。最初のチャットを開始すると表示されます。表示されていない場合は **Sessions** の横にある **+** を選んで、最初のチャットを開始します。
- **Sessions** — リポジトリ フォルダーと、その中のエージェント セッションをまとめます。`tailspin-toys` などのリポジトリ名を選ぶとリポジトリ ビューが開き、その下のセッションを選ぶと会話に戻れます。各セッションは独立した workspace で実行されるため、変更を競合させずに複数の作業を並行できます。最初のセッションは星評価の追加で作成します。

ワークショップを進めながら、workspace の各領域を確認していきます。

> [!TIP]
> 分からないことがあれば Copilot に質問してください。操作方法や実現可能性を確認すると、Copilot が案内してくれます。

### 用意されたバックログを確認する

ほとんどのプロジェクトにはバックログがあります。Tailspin Toys も同様です。テンプレートを作成したときに追加されたバックログを確認しましょう。

1. サイドバーの **Sessions** の下にある Tailspin Toys のリポジトリ フォルダーを選択します。個別のセッションではありません。次に、リポジトリの上部ナビゲーションにある **Issues** を選択します。
2. Issue 番号ではなく、次のタイトルで検索します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Issue を選択して詳細を読みます。各 Issue からエージェント セッションを開始できます。最初の小さな変更を完了した後、フィルタリング Issue に取り組みます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧には、Copilot app に追加したリポジトリの項目だけが表示されます。他のリポジトリの作業項目も確認するには、そのリポジトリをアプリに追加してください。

## 簡単なチャットを試す

アプリの使い方を知るには、アプリ自体について質問するのがよい方法です。**Quick chat** は、ブランチや worktree を作らずに質問やアイデア出しができるため、手軽な一時的な質問に適しています。セッションは必要ありません。

1. サイドバーの **Chats** の横にある **+** を選択して、新しいチャットを開きます。**Chats** がまだ表示されていない場合は、**Sessions** の横にある **+** を選択して最初のチャットを始めます。その後 **Chats** が表示されます。
2. 次の質問で、アプリのセッションの仕組みを確認します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで応答を読みます。各セッションは独立した Git worktree で実行されるため、変更を競合させずに複数のエージェントを並行実行できます。会話を続けることも、新しいチャットを開始することもできます。

## まとめと次のステップ

おめでとうございます。GitHub Copilot app をインストールし、プロジェクトを接続して workspace を確認しました。次のことを学びました。

- アプリをインストールして GitHub にサインインする。
- GitHub リポジトリからプロジェクトを追加する。
- workspace の使い方と、**Issues** に用意されたバックログの確認方法。
- 手軽な質問に quick chat を使う方法。

次は[最初のエージェント セッションを開始し][next-lesson]、ゲーム カードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app の使用を開始する][getting-started]
- [GitHub Copilot app でエージェント セッションを使う][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
