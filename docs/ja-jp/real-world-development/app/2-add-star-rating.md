---
title: "レッスン 2 - 星評価を追加する: 小さな改善"
description: "GitHub Copilot app で最初のエージェント セッションを開始し、ゲーム カードを変更して、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

workspace を確認し、quick chat を試したので、**エージェント セッション**を開始してプロジェクトに最初の変更を加えましょう。小さな変更から始めます。ゲームのデータには星評価がすでにありますが、ホームページのゲーム カードには表示されていません。エージェントに表示を依頼し、変更を確認して、最初のプルリクエストとしてマージします。

このレッスンでは、次のことを行います。

- エージェント セッションを開始し、セッションの構成を学びます。
- エージェントに目的を絞った小さな変更を依頼します。
- workspace の差分ビューで変更をレビューします。
- アプリをローカルで実行し、ブラウザーで変更を確認します。
- 最初のプルリクエストを作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。一方、ホームページのゲーム カードに表示されるのは、タイトル、カテゴリ、出版社、説明だけです。ウォームアップとして、各カードに既存の評価を表示させます。最初のセッションにぴったりな、小さく独立した変更です。

## セッションの構成

**セッション**は、専用の独立した workspace でエージェントと会話する場所です。各セッションには**専用の Git worktree とブランチ**が割り当てられます。これにより、機能追加とバグ修正など複数のセッションを同時に実行しても、変更が競合しません。セッションはサイドバーでリポジトリごとにまとめられています。任意のセッションを選択して切り替えます。

セッション内では、エージェントとの**会話**、ファイルを調べて編集する際の**ツール操作**、差分とともに表示される**変更ファイルの一覧**を確認できます。

## セッションを開始して変更を依頼する

新しいセッションを開始して、プロジェクトの調査と機能実装に取りかかりましょう。[アプリのセットアップ][prior-lesson]で、GitHub リポジトリからプロジェクトを追加しました。そのリポジトリ用のセッションを作成し、変更を依頼します。

1. GitHub Copilot app に戻るか、アプリを開きます。
2. サイドバーの上部にある **+** を選択してセッションを開始します。
3. リポジトリとして `tailspin-toys` を選択します。
4. プロンプト ボックスの下で **new working tree** と **Interactive** モードを選びます。次のプロンプトで変更を依頼します。

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. <kbd>Enter</kbd> を押して、Copilot にプロンプトを送信します。

Copilot app はまず新しい worktree、つまりプロジェクトの分離されたコピーを作成します。続いてプロジェクトを調べ、機能追加に必要なファイルを見つけてコードを作成します。これで Copilot app を使った新機能の追加は完了です。

## 差分をレビューする

小さな変更であっても、AI が生成した変更はすべてマージ前にレビューします。Copilot app で変更を確認しましょう。

1. アプリの右上にある **Toggle review panel** を選択します。開いたパネルで **Changes** を選択し、変更されたファイルと差分を確認します。

    ![Create PR の右側にある Toggle review panel ボタンを矢印で示した GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲーム詳細の表示に使われる主要ファイル `GameCard.astro` にコードが追加されていることを確認します。評価があれば表示し、`starRating` が `null` なら `No rating yet` を表示する小さなコード ブロックが追加されます。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot を含む生成 AI ツールは決定論的ではなく、確率的に動作するため、生成されるコードは上記と異なる場合があります。似た実装になるはずです。

## 変更を確認する

ブラウザーを開く前に、エージェントが実行した自動チェックの結果を確認します。数値の `starRating` と `null` の場合の表示をテストがカバーしていることを確認してください。前提条件が不足していたり、チェックがスキップされたりしている場合、成功とはみなせません。インストールを承認する前に内容を確認してください。

コードを読んだだけで動作すると判断するのではなく、Copilot に Web サイトを起動してもらい、更新された UI を確認します。サイトを起動させ、ブラウザー キャンバスで開きましょう。

> [!TIP]
> Canvas は Copilot app 内で直接利用できる対話型ウィジェットです。後のレッスンではカスタム キャンバスを確認して作成します。ここでは組み込みのブラウザー キャンバスを使います。

1. 次のプロンプトで、Copilot にアプリを起動してブラウザー キャンバスにページを表示するよう依頼します。

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. しばらくするとアプリが起動し、Copilot app 内にブラウザー ウィンドウが表示されます。
3. 評価付きのゲーム カードに5段階の評価が表示されることを確認します。
4. 確認が終わったら、次のプロンプトでこのセッション用に起動した開発サーバーを停止するよう Copilot に依頼します。

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 最初のプルリクエストを作成してマージする

機能を実装できました。次はプルリクエスト (PR) を作成して、変更を既存のコードベースにマージします。

1. 右上の **Create PR** を選択します。
2. サインインを求められた場合は、**Sign in with your browser** を選び、認証手順に従います。
3. PR 作成前に関連 Issue が必要であると Copilot から案内された場合は、その手順に従うよう確認します。
4. Copilot が PR を作成します。
5. チャットのすぐ上にある **PR** バブルを選択し、レビュー パネルで PR を開きます。ここで必要に応じて内容を確認できます。
6. 問題がなければ **Ready to merge** を選択します。
7. 新しいダイアログで **Merge pull request** を選択し、PR をマージします。

## まとめと次のステップ

おめでとうございます。GitHub Copilot app を使って最初の変更をリリースしました。具体的には、次のことを行いました。

- エージェント セッションを開始し、その構成を学びました。
- エージェントにゲーム カードの目的を絞った小さな変更を依頼しました。
- workspace の差分ビューで変更をレビューしました。
- アプリをローカルで実行し、ブラウザーで星評価を確認しました。
- 1つ目の PR を作成し、チェックをレビューして、明示的にマージしました。

次は[フィルタリング Issue から始め、Plan と Autopilot モードを使って][next-lesson]、より大きな機能を作成します。

## リソース

- [GitHub Copilot app でエージェント セッションを使う][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#github-copilot-app-をインストールして設定する
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
