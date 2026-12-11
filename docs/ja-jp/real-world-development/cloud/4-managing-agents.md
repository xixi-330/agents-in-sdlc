---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の2つの演習では、Copilot cloud agent にユーザー エクスペリエンスの改善や機能追加に関する3つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクの状況を監視することも重要です。

cloud agent に割り当てたタスクを管理するツールはいくつかあります。GitHub.com の[agents ページ][agents-page]もその一つです。この mission control では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行内容を調べたり、進行中のセッションに指示を追加したりできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視します。
- 進行中のセッションに指示を追加して、機能を拡張します。

## シナリオ

エージェントにハイ コントラスト モードの作成を依頼した後、チームはライト モードも追加したいと考えました。サイトのスタイルを更新し、切り替え機能を追加しているため、ライト モードも含めるのが自然です。エージェントの作業を導き、ハイ コントラストだけでなくライト モードも追加させます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状況を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインのタスク一覧を確認します。割り当てたタスクとして、次のものが表示されます。
    - コードベースのドキュメントを更新する。
    - ゲームを変更するための API を生成する。
    - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを選択し、Copilot が実行した作業を確認します。たとえば次の内容が表示されます。
    - リポジトリの checkout。
    - Copilot の作業環境の作成。
    - MCP サーバーの設定。
    - 割り当てられたタスクを完了するための作業。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や実施方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを確認し、作業を監視できます。

## Cloud agent に指示を追加する

実行中のタスクを確認したので、エージェントにハイ コントラスト モードだけでなくライト モードも追加するよう依頼します。

1. ハイ コントラスト モードを追加しているセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状況によって異なります。

    ![Mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セッションを数分間確認し、セットアップが完了して作業が始まったことを示すメッセージが表示されるまで待ちます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![agents ページで「Steer active session while Copilot is working」ダイアログが強調表示された cloud agent タスクの画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に取り込むことを確認します。

## Copilot に作業を続けてもらう

前回と同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行していた手順が終わると、新しい依頼が作業に反映されます。

この作業にも数分かかります。ここで少し休憩して、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視し、導くための中心となる Copilot agents ページを確認しました。mission control から、進行中と完了済みのタスクを追跡し、実行中の作業をレビューし、進行中のタスクに指示を追加できます。

次の概念を確認しました。

- mission control と agents ページで cloud agent のタスクを監視する。
- 進行中のセッションに指示を追加して機能を拡張する。

Copilot がアクセシビリティ機能を作成している間に、次は[Copilot が作成したプルリクエストを反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
