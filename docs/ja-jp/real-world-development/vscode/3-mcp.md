---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

Agent mode でフィルタリング機能を作成しました。プルリクエストを開く前に、ブラウザーで実際に動くことを確認します。アプリを手動で操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーを操作してテストしてもらいましょう。その後、ブランチを公開して PR を開きます。

この演習では、次のことを行います。

- Model Context Protocol (MCP) とは何か、MCP サーバーが Copilot にツールを追加する仕組みを学びます。
- Playwright MCP サーバーを workspace に追加します。
- Copilot に Playwright MCP を使ってブラウザーでフィルタリング機能を手動テストしてもらいます。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成します。

## Model Context Protocol (MCP) とは

Agent mode は、エディターの外部にある機能を利用するとさらに便利になります。Copilot が外部ツールに接続する方法が Model Context Protocol (MCP) です。エージェントが外部のツールやサービスと通信するための標準です。

![agent mode の内部構造と、コンテキスト、LLM、MCP サーバーや VS Code 拡張機能から提供されるツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部ツールやサービスと通信する仕組みを提供します。MCP を利用すると、AI エージェントはリソースを使って最新情報にアクセスしたり、ツールを使ってユーザーに代わる操作を実行したりできます。

これらのツールとリソースには、AI エージェントと外部のツールやサービスをつなぐ MCP サーバーを介してアクセスします。MCP サーバーは、既存の API や NPM パッケージなどのローカル ツールとの通信を管理します。各 MCP サーバーは、AI エージェントが利用できるツールとリソースを提供します。

よく利用される MCP サーバーには、次のものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API にアクセスできます。新しいリポジトリの作成、既存のリポジトリの更新、Issue やプルリクエストの管理などを実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化機能を提供します。Web ページへの移動、フォームへの入力、ボタンの選択などを実行できます。

さまざまなツールやリソースにアクセスできる MCP サーバーが他にも多数あります。GitHub は、エコシステム内の MCP を見つけやすくし、貢献を促進するために [MCP レジストリ](https://github.com/mcp)をホストしています。

> [!CAUTION]
> セキュリティの観点から、MCP サーバーはプロジェクト内の他の依存関係と同様に扱ってください。利用前にソース コードを注意深くレビューし、公開元を確認して、セキュリティへの影響を検討します。信頼できる MCP サーバーのみを利用し、機密リソースや操作へのアクセスを許可する際は慎重に判断してください。

## MCP の設定を確認する

`.vscode/mcp.json` ファイルで、この VS Code workspace から利用できる MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` サーバーがすでに設定されていることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

`github` の設定はプロジェクト テンプレートに含まれています。そのため、前の演習で Copilot が Issue のバックログを読み取れました。[GitHub リモート MCP サーバー][remote-github-mcp-server]を使うため、ローカルにインストールする必要はありません。VS Code は HTTP 経由で接続し、Copilot がツールを初めて使うときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次は2つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は、Copilot が操作できるブラウザーを提供します。機能をテストするために利用します。

1. `.vscode/mcp.json` で `github` と並べて `playwright` エントリを追加し、ファイルが次のようになるようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` はローカル サーバーです。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` フラグは Playwright を画面なしで実行するように指定します。Codespace にはブラウザー ウィンドウを表示するデスクトップがないため必要です。

> [!NOTE]
> Tailspin Toys プロジェクトは E2E テストに Playwright を使うため、通常は Playwright 用ブラウザーもインストール済みです。ブラウザーが見つからないと Copilot が報告した場合は、`npx playwright install chromium` を実行してから再試行してください。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**必要に応じて**起動します。Copilot が初めてサーバーのツールを必要とするときにサーバーを起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリ上部に表示された **Start** 操作を選択し、サーバーを今すぐ起動して設定が正しいことを確認します。
2. VS Code からサーバーを信頼するか尋ねられた場合は、設定を確認し、サーバーを起動できるよう信頼します。

手動での起動は省略できます。その場合は、次の手順で Copilot が初めてツールを使うときに VS Code がサーバーを起動し、信頼を確認します。

## フィルタリング機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot が実際のブラウザーを操作できます。自分でアプリを操作する代わりに、エージェントにページを開かせ、移動し、フィルターを適用し、結果を読み取って報告させます。会話を続けたまま、機能が期待どおりに動くことをすばやく確認できます。

Playwright MCP サーバーは、スクリーンショットではなくページの[アクセシビリティ ツリー][playwright-mcp-server]を利用します。ボタン、リンク、リスト項目などの構造化されたラベル付き要素を基にエージェントが推論します。支援技術と同じように情報を取得するため、機能の簡易テストがアクセシビリティの確認にもなります。

サーバーが接続され、アプリが実行中であることを確認したら、次のプロンプトで Copilot にフィルタリング機能を確認してもらいます。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各手順を実行して結果を報告します。Issue に記載された受け入れ基準とレポートを比較します。動作に問題があれば、プルリクエストを開く前に追加の質問をしたり、コードの修正を依頼したりします。

> [!NOTE]
> テストするには、アプリが `http://localhost:4321` で実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送る前にもう一度起動してください。Copilot が Playwright MCP サーバーを初めて使うときに、ブラウザーをダウンロードする場合があります。ブラウザーが見つからないと報告されたら、`npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認したので、チームのレビューに向けてプルリクエスト (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルに移動し、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更をステージングします。
3. **Sparkle** ボタンを使って commit メッセージを生成します。

   ![変更されたファイルが表示された Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してリポジトリにブランチを push します。

## プルリクエストを作成する

プルリクエストは github.com や GitHub コマンド ライン インターフェイス (CLI) などから作成できます。GitHub Copilot を利用しているので、PR の作成も依頼しましょう。Copilot が関連 Issue を見つけ、PR と関連付けます。

1. Copilot Chat パネルに移動し、**New Chat** を選んで新しいセッションを開始します。
2. GitHub ツールを使えるよう、agent picker で **Agent** が選択されていることを確認します。
3. 次のプロンプトで Copilot に PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報を収集して操作を実行するために **Continue** を求めたら、必要に応じて選択します。GitHub ツールを初めて使うときに GitHub の認証を求められることがあります。指示に従って認証します。
5. Copilot が Issue を検索し、適切なものを見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択してプルリクエストをレビューします。**まだマージしないでください**。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol (MCP) とは何か、MCP サーバーが Copilot にツールを追加する仕組みを学びました。
- Playwright MCP サーバーを workspace に追加しました。
- Copilot に Playwright MCP を使わせ、リリース前にブラウザーでフィルタリング機能をテストしました。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成しました。

MCP サーバーを使って機能をテストしましたが、MCP は Copilot を拡張する方法の一つにすぎません。次は、アクセシビリティ レビューのような特定のタスクを効率化する[カスタム エージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
