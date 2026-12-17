---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

agent mode でフィルター機能を作成しました。プルリクエストを作成する前に、ブラウザーで動作を確認しましょう。自分でアプリを操作する代わりに、**Playwright MCP サーバー**を接続して、Copilot に実際のブラウザーで機能をテストしてもらいます。その後、ブランチを公開して PR を作成します。

この演習では、次の操作を行います。

- Model Context Protocol (MCP) とは何か、MCP サーバーが Copilot にツールを追加する方法を学びます。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot に Playwright MCP を使って、ブラウザー上でフィルター機能を手動テストするよう依頼します。
- ブランチを公開し、フィルター機能のプルリクエストを作成します。

## Model Context Protocol (MCP) とは

エディターの外部に接続できると、agent mode はさらに便利になります。Copilot が外部ツールを使う方法が Model Context Protocol (MCP) です。エージェントが外部のツールやサービスと通信するための標準です。

![agent mode の内部とコンテキスト、LLM、ツール (MCP サーバーや VS Code 拡張機能が提供するツールを含む) との連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントは外部のツールやサービスと通信できます。AI エージェントは MCP を使って、外部ツールやサービスとリアルタイムにやり取りできます。これにより、最新情報 (リソース) にアクセスしたり、ユーザーに代わって操作 (ツール) を実行したりできます。

ツールやリソースには、AI エージェントと外部のツールやサービスをつなぐ MCP サーバーを通じてアクセスします。MCP サーバーは、AI エージェントと外部ツール (既存の API や NPM パッケージなどのローカルツール) との通信を管理します。各 MCP サーバーは、AI エージェントが利用できるツールやリソースのセットを提供します。

広く使われている MCP サーバーの例を紹介します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理するための API を提供します。リポジトリの作成や更新、issue やプルリクエストの管理などを AI エージェントが実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー操作機能を提供します。ウェブページへの移動、フォームへの入力、ボタンの選択などを AI エージェントが実行できます。

ほかにも、さまざまなツールやリソースを提供する MCP サーバーがあります。GitHub は、エコシステム内のサーバーを見つけやすくし、貢献を促進するために [MCP レジストリ](https://github.com/mcp)を公開しています。

> [!CAUTION]
> セキュリティの観点では、MCP サーバーをプロジェクト内のほかの依存関係と同じように扱ってください。利用する前にソースコードを確認し、発行元を検証して、セキュリティ上の影響を検討します。信頼できる MCP サーバーだけを使い、機密リソースや操作へのアクセスを許可するときは注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースで使う MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` サーバーが設定されています。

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

この `github` エントリはプロジェクトテンプレートに含まれています。そのため、前の演習で Copilot が issue のバックログを読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使うため、ローカルにインストールする必要はありません。VS Code は HTTP 経由で接続し、Copilot が初めてツールを使うときに GitHub で認証します。

## Playwright MCP サーバーを追加する

続いて、2 つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]によって Copilot がブラウザーを操作できるようになり、機能をテストできます。

1. `.vscode/mcp.json` に `github` と並べて `playwright` エントリを追加し、ファイルを次のようにします。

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

リモートの `github` サーバーとは異なり、`playwright` はローカルサーバーです。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` フラグを指定すると、ブラウザーのウィンドウを表示せずに Playwright を実行できます。デスクトップ環境がない Codespace では、この設定が必要です。

> [!NOTE]
> Tailspin Toys プロジェクトでは、エンドツーエンドテストに Playwright をすでに使っているため、必要なブラウザーも通常はインストール済みです。Copilot からブラウザーがないと報告された場合は、`npx playwright install chromium` を実行してから、もう一度試してください。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**必要に応じて**起動します。Copilot がサーバーのツールを初めて使うときにサーバーが起動し、信頼するか確認されます。

1. `.vscode/mcp.json` の `playwright` エントリの上に **Start** が表示されます。選択してサーバーを起動し、構成が正しいことを確認します。
2. VS Code からサーバーを信頼するか尋ねられた場合は、構成を確認して信頼するよう選択し、サーバーを起動します。

手動で起動する手順は省略できます。その場合は、次の手順で Copilot が初めてツールを使うときに VS Code がサーバーを起動し、信頼するか確認します。

## フィルター機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot が実際のブラウザーを操作できます。自分でアプリを操作して確認する代わりに、エージェントがページを開き、移動し、フィルターを適用して、結果を確認して要約します。会話を離れずに機能の動作を確認できる、すばやい方法です。

内部では、Playwright MCP サーバーはスクリーンショットではなく、ページの[アクセシビリティツリー][playwright-mcp-server]を使います。つまり、エージェントは支援技術と同じように、ボタン、リンク、リスト項目などの構造化されたラベル付き要素をもとに判断します。簡単な動作確認が、アクセシビリティの基本的な確認にもなります。

サーバーが接続され、アプリが実行中であることを確認してから、次のプロンプトを Copilot に送信します。

```text
Playwright MCP サーバーを使って、実行中の http://localhost:4321 のアプリをブラウザーで開き、新しいゲームのフィルタリング機能を検証してください。

1. ゲーム一覧ページに移動し、表示されているゲームの数を確認します。
2. カテゴリフィルターを適用し、該当カテゴリのゲームだけが表示されることを確認します。
3. フィルターを解除してから出版社フィルターを適用し、その出版社のゲームだけが表示されることを確認します。
4. カテゴリと出版社のフィルターを組み合わせ、両方の条件が結果に反映されることを確認します。

各手順で確認できた内容を報告し、期待どおりに動作しない点があれば指摘してください。
```

Copilot は Playwright MCP サーバーでブラウザーを起動し、各手順を実行して、結果を報告します。issue の受け入れ条件と結果を照らし合わせてください。問題がある場合は、フォローアップを依頼するか、プルリクエストを作成する前にコードの修正を依頼します。

> [!NOTE]
> テストするには、`http://localhost:4321` でアプリが実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送る前に再起動してください。Copilot が Playwright MCP サーバーを初めて使うときにブラウザーをダウンロードする場合があります。ブラウザーがないと報告されたら、`npx playwright install chromium` を実行してから、もう一度試してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
## ブランチを公開してプルリクエストを作成する

機能の動作を確認できたので、チームでレビューするためのプルリクエスト (PR) を作成します。まず、`filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルに移動し、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更をステージングします。
3. **Sparkle** ボタンを選択してコミットメッセージを生成します。

   ![Source Control パネルに Copilot の変更が表示されたスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択し、ブランチをリポジトリにプッシュします。

## プルリクエストを作成する

プルリクエストは github.com や GitHub コマンドラインインターフェイス (CLI) などで作成できます。GitHub Copilot を使っているので、PR の作成も依頼しましょう。関連する issue を見つけて、PR に関連付けられます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. GitHub ツールを使えるように、エージェント選択メニューで **Agent** が選択されていることを確認します。
3. 次のプロンプトを送信し、Copilot に PR の作成を依頼します。

   ```plaintext
   リポジトリ内でカテゴリと出版社によるフィルタリングに関する issue を探してください。現在のブランチから新しいプルリクエストを作成し、正しい issue に関連付けてください。
   ```

4. Copilot が情報を集めたり操作したりするために **Continue** を求めた場合は、必要に応じて選択します。GitHub ツールを初めて使うときに認証を求められた場合は、指示に従って認証します。
5. Copilot が issue を探し、適切なものを見つけて PR を作成する様子を確認します。
6. Copilot が作成したリンクを選択し、プルリクエストをレビューします。**まだマージしないでください**。

## まとめと次のステップ

この演習では、次の操作を行いました。

- Model Context Protocol (MCP) とは何か、MCP サーバーが Copilot にツールを追加する方法を学びました。
- Playwright MCP サーバーをワークスペースに追加しました。
- ブラウザーでフィルター機能を手動テストするために Playwright MCP サーバーを使いました。
- ブランチを公開し、フィルター機能のプルリクエストを作成しました。

MCP サーバーを使って機能を**テスト**しました。MCP は Copilot を拡張する方法の 1 つです。次は、アクセシビリティレビューなどの作業に役立つ[カスタムエージェント][next-lesson]を作成しましょう。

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
