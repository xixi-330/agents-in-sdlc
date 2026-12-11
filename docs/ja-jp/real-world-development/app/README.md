---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は Copilot CLI を基盤としたデスクトップ アプリケーションで、エージェント駆動の開発に集中できるワークスペースを提供します。複数のエージェント セッションを並行して実行し、セッション モードを切り替え、共有キャンバスを使い、GitHub Issue とプルリクエストをネイティブに管理できます。**Agent Merge** は、rebase、レビュー フィードバック、継続的インテグレーション (CI) の修正、マージを通じてプルリクエストを進めます。

このワークショップでは、Tailspin Toys の一連のワークフローに沿って作業します。

1. プロジェクトを準備し、アプリをインストールしてリポジトリを接続し、workspace と用意されたバックログを確認します。
2. 星評価の小さな変更を行い、ブラウザーで確認して、最初のプルリクエスト (PR) を手動でマージします。
3. フィルタリング Issue から始め、**Plan** モードで方針を決め、**Autopilot** モードで実装し、**Interactive** モードでレビューします。
4. リポジトリの instructions を更新し、フィルタリング作業に適用します。
5. 既存の `quality-checks` skill をカスタマイズし、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルタリングを確認します。
7. QA カスタム エージェントを作成して、要件、カバレッジ、検証の根拠をレビューします。
8. フィルタリングの変更全体をレビューし、2つ目の PR に Agent Merge を使います。
9. キャンバスが利用可能か確認し、Database Explorer を使います。リポジトリに関連付けられたトリアージ キャンバスを作成してテストします。必要な機能を利用できない場合は、ブロッカーを記録して読み取り専用の代替方法を使うか、まとめに進みます。

ワークショップに集中できるよう、PR は2つ作成します。1つ目は星評価、2つ目は instructions の更新、skill の更新、QA プロファイル、テストを含むフィルタリングです。それぞれ、更新した `main` から開始します。フィルタリングと品質ワークフローでは、1つのセッション、worktree、ブランチを共有し、各ツールを学びながら作業を引き継ぎます。最後のキャンバス演習では同じセッションを使い、PR ワークフローを繰り返さず、共有キャンバスの作成とテストに集中します。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトのコピーを作成する |
| [1. Copilot app をインストールする][ex1] | セットアップ | アプリをインストールし、プロジェクトを接続して workspace を確認する |
| [2. 星評価を追加する: 小さな改善][ex2] | 最初の変更 | 既存の評価と未評価時の表示を追加し、最初の PR をマージする |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | Issue から機能を計画し、Autopilot で実装して、Interactive モードでレビューする |
| [4. カスタム instructions で Copilot を導く][ex4] | コンテキスト | instructions を確認して更新し、フィルタリングに適用する |
| [5. quality-checks skill をカスタマイズして使う][ex5] | 繰り返し可能なチェック | 既存の skill を確認し、レポート形式を変更して実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーによる確認 | Customize から MCP を設定し、フィルタリングの動作を確認する |
| [7. QA エージェントを作成して使う][ex7] | 要件とカバレッジ | 専門プロファイルを作成して選択し、検証の根拠を集める |
| [8. 機能の PR を作成してマージする][ex8] | レビューとマージ | フィルタリング、instructions、skill、QA プロファイル、テストをレビューし、2つ目の PR に Agent Merge を使う |
| [9. キャンバスを確認して作成する][ex9] | 共同作業 | Database Explorer を使い、リポジトリに関連付けたトリアージ キャンバスを作成してテストする |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、成果物、追加リソースを確認する |

## 前提条件

このワークショップに参加する前に、次の準備をしてください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] **macOS、Linux、Windows** を実行しているコンピューター
- [ ] コンピューターに [Git][install-git] がインストールされていること

> [!TIP]
> 有料プランを利用していない場合、認定学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使う agent、MCP、コード レビュー、Copilot CLI の機能が含まれるため、すべてのハーネスを完了できます。

> [!NOTE]
> Copilot app は Codespace ではなくローカル コンピューターで動作します。[前提条件の演習][ex0]では、アプリをインストールする前に Node.js をインストールし、プロジェクトのコピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使う場合、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。これは Copilot CLI のポリシーとは別です。

## はじめに

**[前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
