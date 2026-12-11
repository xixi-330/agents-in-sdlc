---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "フィルタリング、instructions、skill の更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルタリングの実装、instructions の更新、skill の更新、品質保証 (QA) プロファイル、テストはすべて1つのブランチに保存されています。まとめてレビューし、プルリクエストを作成しましょう。星評価のプルリクエスト (PR) は自分でマージしましたが、今回は **Agent Merge** にプロセスを管理させます。

> [!NOTE]
> 通常は、機能、instructions の更新、skill の更新、QA エージェントをいくつかの PR に分けます。ワークショップを簡潔にするため、フィルタリングと品質ワークフロー全体を1つのセッションとブランチにまとめ、この PR に含めています。

このレッスンでは、次のことを行います。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学びます。
- 機能 PR 全体と検証の根拠を確認します。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認します。

## シナリオ

フィルタリング機能の作業を通して、Copilot で機能を計画、実装、検証してきました。Tailspin Toys は、マージを許可するかどうかは開発者が管理しながら、残りの PR 作業を自動化したいと考えています。

## Agent Merge について

**Agent Merge** は、GitHub Copilot app でプルリクエストをマージ可能にするために必要な残りの作業を自動化します。有効にすると、アプリのセッションがプルリクエストを読み込み、ブロッカー (失敗した継続的インテグレーション (CI) チェック、レビュー コメント、必要な rebase など) に対応し、GitHub が許可するとマージします。バックグラウンドで実行され、アプリを再起動しても継続し、PR がマージされると自動的に停止します。

これまでは、自分で **Merge pull request** を選択していました。Agent Merge にその作業を任せることもできますが、コードの編集やマージには、引き続き明示的な許可が必要です。マージ権限を許可する前に、許可される操作と作業内容を確認してください。

## Agent Merge で PR を管理する

コードの作成とレビューが完了したので、Agent Merge に PR のプロセスを管理させましょう。

1. agent picker から **Default agent** を選択します。
2. **Create PR** の隣にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択してプロセスを開始します。ドロップダウンのオプションを選ぶだけでは開始されません。

Agent Merge が作業を開始します。次の処理を行います。

- タイトルと説明を付けてプルリクエストを作成する。
- Issue からセッションを開始した場合は、説明の本文で関連 Issue を参照する。
- 対象ブランチに rebase し、マージ競合があれば対処する。
- CI プロセスを監視して、すべてのチェックが成功するようにする。
- 他の開発者や Copilot コード レビューからのフィードバックを監視し、コメントを解決するための更新を行う。
- すべてのチェックが成功したら、任意で PR を自動的にマージする。

すべてのチェックが成功したら、Agent Merge に PR もマージさせます。

5. マージを許可する前に、PR の差分と検証の根拠をレビューします。
6. **Agent Merge** の隣にあるドロップダウンを選択します。
7. **Merge pull request** の横にチェックが付いていることを確認します。
8. 次のように、エージェントに明示的にマージを依頼します。

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 進行状況を確認し、報告されたブロッカーを解決します。続行前に PR の状態が **Merged** であることを確認してください。マージ権限の有効化やエージェントの実行中表示だけでは、マージ完了の確認にはなりません。

> [!IMPORTANT]
> Agent Merge は、リポジトリ保護の仕組みや権限不足を回避しません。続行する前にブロッカーを解決してください。

## まとめと次のステップ

コードの生成やテスト、検証だけでなく、プルリクエストのプロセスも自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学びました。
- 機能 PR 全体と検証の根拠を確認しました。
- レビュー後に Agent Merge を許可し、PR がマージされたことを確認しました。

次は[既存のキャンバスを使い、トリアージ キャンバスを作成します][next-lesson]。エージェントとともに作業を調べ、計画し、視覚化する方法を学びます。

## リソース

- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
