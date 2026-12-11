---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、レポート形式をカスタマイズしてフィルタリングを検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことだけが開発ではありません。手動でコードの動作を確認し、instruction ファイルで規約に従うよう設定しました。では、テストや lint、継続的インテグレーション (CI) の他の作業はどうでしょうか。

このようなタスクには、**agent skills** が最適です。skill を使うと、こうした操作を適切に実行する方法を Copilot に伝えられます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認します。
- 結果のレポート形式をカスタマイズします。
- skill を再読み込みして実行します。

## シナリオ

Tailspin Toys では、ユニット テスト、lint、型チェックに `quality-checks` skill を使っています。チームでは結果を読みやすくするため、レポートを改善したいと考えています。

## Instructions、スクリプト、リソース

Agent skill は、再利用可能なタスクの instructions、実行可能なスクリプト、補助リソースをまとめ、エージェントが必要に応じて読み込むものです。基本は、skill 名のフォルダーと、その中にある `SKILL.md` という Markdown ファイルで構成されます。Markdown には、skill の名前と説明を定義する frontmatter、skill の概要、呼び出すタイミングのガイダンスを記載します。必要に応じて、フォルダーにスクリプトやその他のリソース用のサブフォルダーを追加できます。

> [!NOTE]
> skill に追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトにあるコマンドを使うため `SKILL.md` のみで構成されています。

skill は、チーム全体で共有して再利用できるようプロジェクトの `.github/skills` に配置するか、ユーザーの skill フォルダー `~/.copilot/skills` に配置できます。

## Skill を確認する

ユニット テスト、lint、型チェックの実行に向けて、Tailspin Toys チームが作成した `quality-checks` skill を確認しましょう。

1. Codespace に戻ります。Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭にある `name` と `description` を読みます。description は Copilot が skill を呼び出すタイミングの判断に使われます。
3. instructions を読み、テストと lint のプロセスをどう導くか確認します。
4. まだ **Results output formatting** セクションがないことを確認します。

## 変更を加える前に Skill を実行する

Copilot CLI から直接 skill を呼び出すことも、自然な言葉で依頼することもできます。3種類のチェックを実行するよう Copilot に依頼しましょう。

1. Interactive モードでフィルタリングの会話に戻ります。
2. 次のプロンプトを送ります。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

実行した内容、成功したかどうか、ツールから報告された内容が分かる、よりよいレポートにしたいと考えています。レポートを作成するよう skill を更新しましょう。

1. `.github/skills/quality-checks/SKILL.md` を開き直します。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新した Skill を実行する

更新した skill を実行し、動作を確認します。Copilot CLI は会話を再起動せずに、編集された skill を再読み込みできます。

1. 次のコマンドを入力します。

   ```plaintext
   /skills reload
   ```

2. 先ほどとまったく同じプロンプトを使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後のレポートを読み、最初の結果と比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして使いました。このレッスンでは、次のことを行いました。

- ユニット テスト、lint、型チェックを実行する `quality-checks` skill を確認しました。
- 結果のレポート形式をカスタマイズしました。
- skill を再読み込みして実行しました。

この変更はフィルタリングの機能 PR に含めます。次は[Playwright MCP サーバーを使って][next-lesson]、Copilot がサイトを直接操作できるようにします。

## Skill の例

コミュニティの次の例は参考資料です。追加のタスクではありません。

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
