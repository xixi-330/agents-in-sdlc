---
title: "レッスン 4 - カスタム instructions で Copilot を導く"
description: "リポジトリの instructions を確認し、ドキュメントの標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行する必要があるなら、その指針を Copilot が参照できるようにします。[Instruction ファイル][instruction-files]では、必要なコードだけでなく、コードの構成方法も説明できます。フィルタリング機能を作成したので、Copilot が使用した instructions を確認し、ドキュメントの標準を追加して、コードに適用しましょう。

このレッスンでは、次のことを行います。

- リポジトリの instructions とパスに応じた instruction ファイルが、エージェントにどう適用されるかを確認します。
- コーディング標準が守られるよう、instructions ファイルを更新します。
- instruction ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば、次のとおりです。

- コメントはコードの言い換えではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` の export 関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記述します。`db` 引数を注入できる場合は、その引数についても記述します。
- 再利用可能な Astro コンポーネントには `Props` の契約を記述し、関連コードが変更されたときはコメントも更新します。
- 既存のフォーマットと lint のガイダンスを維持します。

Instruction ファイルを使い、Copilot がこれらの開発手法に沿ってタスクを実行できるようにします。

## Instruction ファイル

カスタム instructions を使うと、コーディング スタイルや要件を Copilot に伝え、より適切な提案やコード スニペットを得られます。規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体に適用するファイルと、特定の種類のファイルだけに適用するファイルを作成できます。

Instruction ファイルには次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に渡される単一の instruction ファイルです。多くのリクエストに関係するプロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、言語やファイルの種類、タスクに応じたガイドラインを記載します。

> [!NOTE]
> 他の instruction 形式への対応状況は、環境によって異なります。形式に頼る前に、[カスタム instructions の対応状況][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム instructions ファイルを確認する

スターター プロジェクトには、すでに instruction ファイルが用意されています。変更を加える前に、既存の内容を確認して影響を比較しましょう。

1. Codespace に戻ります。
2. Codespaces エディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡単な説明とコーディング ガイダンスを確認します。この instructions は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データレイヤー、テストなどの instruction があることを確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。このフィールドで、instructions を適用するファイルの glob を指定します。
6. `.github/instructions/drizzle.instructions.md` を開き、他の instruction ファイルや既存ファイルへのリンクを確認します。大きな instructions を再利用可能な小さなファイルに分け、Copilot が参考にできる例を示せます。

## チームのガイダンスに合わせて instructions ファイルを更新する

既存のファイルは有用ですが、生成される TypeScript に TSDoc コメントを追加するよう、コアの `copilot-instructions.md` にガイダンスを追加します。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクション (35行目付近) を探します。
2. 最後の箇条書きに次の項目を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを適用する

Copilot CLI は会話開始時にリポジトリの instructions を読み込みます。更新後のガイダンスを使うには、会話を終了して再開します。これにより、機能のコンテキストを保ったまま新しい指示を読み込めます。

1. フィルタリングの会話が開いている場合は、`/exit` を入力して閉じます。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチのリポジトリ ルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   求められた場合は、フィルタリングの会話を選択し、`game-filters-cli` ブランチが checkout されていることを確認します。
3. Copilot に更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI がリポジトリの instructions を読み込む方法を確認し、機能に新しい標準を適用しました。具体的には、次のことを行いました。

- リポジトリの instructions とパスに応じた instruction ファイルがエージェントにどう適用されるかを確認しました。
- instructions ファイルを更新して、コーディング標準が守られるようにしました。
- instructions ファイルがコードに与える影響を確認しました。

次は、再利用可能な `quality-checks` skill を[カスタマイズして実行し][next-lesson]、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI 用のカスタム instructions の追加][instruction-files]
- [カスタム instructions の対応状況][custom-instructions-support]
- [効果的なカスタム instructions を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction ファイルなどのコレクション][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
