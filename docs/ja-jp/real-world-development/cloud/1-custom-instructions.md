---
title: "演習 1 - カスタム instructions (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を利用するときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot が背景情報を知る必要がある場合は、そのコンテキストを参照可能にします。[Instruction ファイル][instruction-files]を使ってガイダンスを提供すると、Copilot に何をしてほしいかだけでなく、どのように実行してほしいかも伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム instructions とパスに応じた instruction ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどう伝わるかを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では変更前後のプロンプトを比較しません。Copilot cloud agent は GitHub Issue に対して非同期で作業するため、リアルタイムの比較が難しいためです。このハーネスの後半で、cloud agent が作成するプルリクエストをレビューするときに、instruction ファイルの影響を確認します。

## Instruction ファイル

### シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば、次のとおりです。

- データレイヤーには、必ずユニット テストを用意します。
- UI はダーク モードにし、現代的な見た目にします。
- TSDoc のドキュメント コメントをコードに追加します。
- 各ファイルの先頭に、ファイルの目的を説明するコメント ブロックを追加します。

Instruction ファイルを使い、Copilot がこれらの開発手法に沿ってタスクを実行できるようにします。

### カスタム instructions

カスタム instructions を使うと、コーディング スタイルや要件を Copilot に伝え、より適切な提案やコード スニペットを得られます。規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体に適用するファイルと、特定の種類のファイルだけに適用するファイルを作成できます。

Instruction ファイルには次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に渡される単一の instruction ファイルです。技術スタック、プロジェクト概要、ベスト プラクティス、全体的なガイダンスなど、ほとんどのチャットや CLI リクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類向けに作成できます。TypeScript や Astro などの言語、UI コンポーネントの作成やユニット テストの追加などのタスクに関するガイドラインを記載します。

> [!NOTE]
> IDE では、instruction ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instructions と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、他の標準形式の instruction ファイルにも対応しています。[詳細][custom-instructions-support]を参照してください。

### Instruction ファイルを管理するためのベスト プラクティス

Instruction ファイルの作成方法を詳しく扱うことはこのワークショップの範囲外ですが、サンプル プロジェクトに含まれるファイルは代表的な方法を示しています。基本方針は次のとおりです。

- `copilot-instructions.md` には、開発するものの説明、プロジェクト構成、全体的なコーディング標準など、プロジェクト全体に関係する指針を記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データレイヤーなどのファイル形式や特定のタスクに関する指針を記載します。
- 自然な言葉を使い、明確なガイダンスと、コードのよい例・悪い例を示します。

Instruction ファイルの作成方法は一つではありません。AI の使い方と同様、実際に試しながらプロジェクトに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な instruction ファイルを用意することをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot に instruction ファイルを生成してもらうこともできます。各環境で方法は異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。この演習で使う環境に応じて、レッスンで手順を説明します。
>
> テンプレートや出発点を探す場合は、instruction ファイル、カスタム エージェント、その他のリソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instructions ファイルを確認する

このリポジトリには、コアの `copilot-instructions.md` と、複数の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開いて確認しましょう。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** の指針も確認してください。これらは Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データレイヤー、テストなどの instruction が含まれています。
4. `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` frontmatter を確認します。これはリポジトリ ルートからの glob で、たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルに適用されます。
5. このプロジェクトのユニット テスト作成に関する指針を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾まで読み、`unit-tests.instructions.md` などの他の instruction ファイルや、プロジェクト内の既存ファイルへのリンクを確認します。これにより大きな instructions を再利用可能な小さなファイルに分け、Copilot がコード生成時に参照する例を示せます (パスはリポジトリではなく instruction ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションではプロジェクトのコーディング標準を説明していますが、まだコード内のドキュメント化を要求していません。次の手順で TSDoc コメントとファイル ヘッダーの規則を追加します。

## リポジトリの新しい標準を追加する

次に行う編集は1つだけです。コード内のドキュメントは TSDoc コメントとファイル先頭のコメント ヘッダーで記述する、というプロジェクト全体の規則を追加します。後の演習で Issue を割り当てると、cloud agent がこの規則を読み込みます。

編集の前にブランチを作成します。cloud agent は Issue の対象ブランチから instructions を読み込みますが、変更をきちんと commit しておきます。

1. Codespace のターミナルで新しいブランチを作成し、切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を提供するファイルです。コード提案を改善するために、コーディング標準を記載しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27行目付近の **Code formatting requirements** セクションを探します。プロジェクトのコーディング標準は記載されていますが、コード内のドキュメント化はまだ指定されていません。
3. 既存の標準の直後に、ファイルのコメント ヘッダーと TSDoc のドキュメント コメントを追加する次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ レベル (`.github/copilot-instructions.md`) に全体的な指針を作成することも、特定の言語、ファイル形式、タスク向けに `*.instructions.md` を作成することもできます。ドキュメント コメントの規則など、プロジェクト全体の標準を定義するにはリポジトリ レベルのファイルが適しています。

## Instruction の更新を commit、push、マージする

Cloud agent は Issue の対象ブランチから instruction ファイルを読み込みます。次の演習では Issue を `main` から Copilot に割り当てるため、更新した instructions が cloud agent に読み込まれるよう `main` にマージする必要があります。

1. ステージングして commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。次の演習で Issue を割り当てると、cloud agent はこの instructions を読み込みます。

> [!TIP]
> ワークショップで `main` に直接作業したい場合は、ブランチを作成する手順を省略して直接 `main` に commit できます。実際のプロジェクトでよく使う進め方を体験できるよう、ここではブランチを作成しています。

## まとめと次のステップ

Copilot がこのプロジェクトで instruction ファイルからコンテキストを読み取る方法を確認し、リポジトリ全体に適用する新しい標準を `.github/copilot-instructions.md` に追加しました。次の演習以降、cloud agent が作成するプルリクエストでその標準が適用されます。

次は[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う instruction ファイル][instruction-files]
- [カスタム instructions を作成するベスト プラクティス][instructions-best-practices]
- [Copilot 向けのカスタム instructions を改善する5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
