---
title: "演習 1 - カスタム instructions (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を利用するときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot が背景情報を知る必要がある場合は、そのコンテキストを参照可能にします。Copilot に特定のコンテキストを伝える方法はいくつかあります。主な方法の一つが、コード生成の指針を提供する[Instruction ファイル][instruction-files]です。

この演習では、次のことを行います。

- リポジトリのカスタム instructions とパスに応じた instruction ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどう伝わるかを確認します。
- 既存の instructions を適用して、フィルタリング用の最初のデータ スライス (出版社ヘルパー) を作成します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。
- 同じプロンプトをもう一度実行し、生成コードが新しい標準に沿うか確認します。
- 次の演習で Copilot が更新されたガイダンスを使えるよう、instructions の変更とフィルタリング用のコードを `main` に commit します。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot の動作は確率的です。この演習では、instructions を更新した後の動作の**傾向**を確認します。生成結果が文字単位で完全に一致する必要はありません。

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

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に渡される単一の instruction ファイルです。多くのチャットや CLI リクエストに関係するプロジェクト全体のコンテキストを記載します。技術スタック、開発内容の概要、ベスト プラクティス、全般的なガイダンスなどが含まれます。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル形式向けに作成できます。TypeScript や Astro などの言語、UI コンポーネントの作成やユニット テストの追加などのタスクに関する指針を記載します。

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
4. `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` フィールドを確認します。これはリポジトリ ルートからの glob で、たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルに適用されます。
5. このプロジェクトのユニット テスト作成に関する指針を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾まで読み、`unit-tests.instructions.md` などの他の instruction ファイルや、既存ファイルへのリンクを確認します。これにより大きな instructions を再利用可能な小さなファイルに分け、Copilot がコード生成時に参照する例を示せます (パスは instruction ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションではプロジェクトのコーディング標準を説明していますが、まだコード内のドキュメント化を要求していません。次の手順で TSDoc のドキュメント コメントとファイル ヘッダーの規則を追加します。

## 変更用ブランチを作成する

ここでは、ベスト プラクティスに沿って変更用ブランチを作成します。

1. 前の演習で使用した Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instructions を更新する**前**に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

カスタム instructions の影響を確認するため、まず現在の instruction ファイルの状態でプロンプトを送ります。その後ファイルを更新し、同じプロンプトを再送信して違いを確認します。

1. 前の演習で開いたエディター タブを閉じ、Copilot に必要なコンテキストだけを渡します。
2. ヘルパー ファイルを作成する場所を Copilot が把握できるよう、`src/lib/publishers.ts` を開きます。
3. Chat ビューの agent picker から **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューで agent picker が選択されている画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送ります。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べて、ヘルパー ファイルとテストを含むコードの変更を適用します。
6. 生成されたヘルパーは、`db` クライアントを最初の引数として受け取り、出版社の型付き配列を返す関数です。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約に基づいています。
7. 生成されたコードには、TSDoc のドキュメント コメントとファイル ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、明示されていなくてもドキュメント コメントが追加される場合があります。その場合も問題ありません。この演習では、instructions を更新した後の一貫性の改善を確認します。

## リポジトリの新しい標準を追加する

`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を提供するファイルです。コード提案を改善するために、コーディング標準を記載しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27行目付近の **Code formatting requirements** セクションを探します。プロジェクトのコーディング標準は記載されていますが、コード内のドキュメント化はまだ指定されていません。そのため、生成されたヘルパーにはドキュメント コメントがありませんでした。
3. 既存の標準の直後に、ファイル ヘッダーと TSDoc のドキュメント コメントを追加する次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ レベル (`.github/copilot-instructions.md`) に全体的な指針を作成することも、特定の言語、ファイル形式、タスク向けに `*.instructions.md` を作成することもできます。ドキュメント コメントの規則など、プロジェクト全体の標準にはリポジトリ レベルのファイルが適しています。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` をクリックして、Copilot が適切なファイルに集中できるようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 生成されたファイルの先頭に、次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 生成された関数に、次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しいプロジェクト標準を Copilot に伝え、次の演習で使う実際のコードに適用しました。

## instructions を commit してブランチを push する

Instruction ファイルも他のファイルと同じようにソース管理します。変更を commit して、リポジトリにブランチを push しましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナル ウィンドウを開きます。
2. ターミナルで `git status` を実行し、instructions とヘルパーの変更があることを確認します。

   ```bash
   git status
   ```

3. ターミナルで instructions とヘルパーの土台となる変更をステージングして commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の更新 (テストなど) が表示される場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. リポジトリにブランチを push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチを push したら、バックログにあるドキュメント標準の Issue と関連付けてプルリクエストを作成します。手動で行うこともできますが、GitHub ツールがプロジェクトに接続されているので Copilot に依頼しましょう。Issue を検索し、Issue を解決する PR を作成してからマージするよう依頼します。

> [!NOTE]
> この演習では初めて Copilot に GitHub 上の操作を依頼します。プロジェクト テンプレートでは GitHub のツールがあらかじめ workspace に接続されています。Copilot が初めてツールを使うときに、VS Code で GitHub へのサインインを求められる場合があります。指示に従って認証してください。この接続の仕組み (Model Context Protocol) は後の演習で学びます。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. instructions ファイルの更新と、今後のフィルタリング作業のために追加した出版社ヘルパーの土台の両方を説明する PR を、現在のブランチから作成するよう Copilot に依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot から GitHub 操作の **Allow** を求められたら、コマンドを確認して適切に許可します。
5. PR が作成されたら、PR をマージしてローカル ブランチを `main` に戻すよう Copilot に依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. GitHub 操作やシェル コマンドの **Allow** を求められたら、コマンドを確認して適切に許可します。

これで GitHub Copilot の支援を使ってプルリクエストを作成し、マージできました。

## まとめと次のステップ

Copilot がこのプロジェクトで instruction ファイルからコンテキストを読み取る方法を確認し、VS Code の Copilot Chat を使って次の作業を行いました。

- 既存の instructions に基づくコード生成プロンプトを送り、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。
- 同じプロンプトを再実行し、生成コードが新しい標準に従うか確認しました。
- instructions の更新とヘルパーの土台を `main` に commit し、次の演習で作業を続けられるようにしました。

次は[agent mode][next-lesson]で、Copilot にコードベース全体に関わる新機能を追加させます。

## リソース

- [GitHub Copilot のカスタマイズに使う instruction ファイル][instruction-files]
- [カスタム instructions を作成するベスト プラクティス][instructions-best-practices]
- [よりよい Copilot 用カスタム instructions を作成する5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム instructions][personal-instructions]
- [Awesome Copilot — instruction ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
