---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能リクエストなど、さまざまな課題があります。GitHub Copilot の cloud agent は、コードの更新や機能の追加などを自律的に実行できます。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。手間のかかるタスクを任せることで、開発を加速し、より重要な作業に集中できます。

この演習では、Copilot cloud agent の次の機能を確認します。

- コード生成環境のカスタマイズ
- 操作を安全に行う方法
- 範囲を明確に定めた issue の重要性
- Copilot への issue の割り当て

## シナリオ

Tailspin Toys には対処したい技術的負債があります。最初のサイトを開発した委託先は、ドキュメントを十分に作成していませんでした。まず、アプリケーション内のエクスポートされたすべての関数に TSDoc のドキュメントコメントを追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示したいとのことです。まだ完成度の高い実装は必要なく、ユーザー体験の受け入れテストに使える状態にしたいと考えています。この作業は現在ブロッカーですが、優先度の高い issue がほかにあります。

こうしたタスクは優先順位が下がりやすく、Copilot cloud agent に任せるのに適しています。cloud agent が非同期に作業している間、開発者は別のタスクに集中できます。その後で作業内容をレビューし、期待どおりか確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)方法など、いくつかの方法で作業を依頼できます。割り当てると、Copilot は進行状況を追跡するドラフトプルリクエストを作成し、環境を準備してタスクに取り組みます。作業中でも完了後でも、Copilot のセッションを詳しく確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える手間を省けるわけではありません。一見簡単な作業でも、詳しく調べると複雑なことがあります。[Copilot cloud agent に依頼するタスクの範囲を明確にする][cloud-agent-best-practices]ようにしてください。AI ペアプログラマーとして扱い、段階を踏んで学び、試し、改善します。生成 AI を利用しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と、それを使って Copilot に指針を伝える方法を紹介しました。カスタム指示の演習をすでに終えている場合は、`.github/copilot-instructions.md` が実際に機能する様子を確認したはずです。まだの場合は、cloud agent に作業を割り当てる前に、このリポジトリに用意された指示ファイルを読み取り専用で確認しておきましょう。後でその影響を確認できます。

次のファイルを、リポジトリの GitHub Web UI または起動済みの Codespace で開きます。

- `.github/copilot-instructions.md` — **コード標準**セクションを確認します。特に TypeScript の規約と TSDoc のドキュメントコメントに関する要件に注目してください。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` フロントマターで、`**/*.test.ts` ファイルに指示が適用されることを確認します。

次のセクションで **Code lacks documentation** issue を cloud agent に割り当てると、これらの指示から TSDoc のドキュメントコメント、TypeScript の規約、コメントヘッダーが反映されるはずです。後の演習で PR をレビューするときに、改めて確認します。

## Copilot cloud agent の開発環境を設定する

誰が担当する場合でも、コードを作成するには通常、特定の開発環境と初期設定が必要です。タスクを Copilot に割り当てる場合も同様です。Copilot はソフトウェアエンジニアのように作業を行います。

Cloud agent は、作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[専用のセットアップワークフロー][setup-workflow]を作成すると、作業開始前に必要なツールや依存関係を使えるように環境をカスタマイズできます。このラボでは、学習を進めやすいように事前設定されています。単一の Astro アプリに必要な Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、マイグレーションとシードが済んだ SQLite データベースを Copilot が利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの「Actions」タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Copilot には独自のトークンが付与されるため、手順に必要な最小限の権限を設定します。
    permissions:
      # セットアップでリポジトリをクローンする場合 (依存関係のインストールなど) は `contents: read` 権限が必要です。クローンしない場合は、セットアップ完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ — Node.js (アプリ全体が Astro + Drizzle/libSQL になりました)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストでデータを利用できるように、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローファイルと同じように見えますが、いくつかのポイントがあります。

- `copilot-setup-steps` という単一のジョブが含まれています。このジョブは、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動実行できます。Copilot が動かすのを待たずに、正常に実行できることを確認できます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、情報が古くなっていたり、まったくなかったりするプロジェクトは少なくありません。こうした技術的負債は、開発の生産性を落とし、コードベースの保守や新しい開発者の受け入れを難しくします。Copilot はドキュメントの作成にも役立つため、この issue は Copilot cloud agent に任せるのに適しています。バックグラウンドで必要なドキュメントを生成してもらい、後の演習で作業を確認します。

1. 新しいブラウザータブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の文を入力します。

    ```plaintext
    関数やメソッドには、役立つ場合に TSDoc のドキュメントコメントを付けるという要件があります。しかし、最近の更新ではこの標準が守られていません。動作を明確にするために必要な箇所へ、ドキュメントコメントを追加してください。
    ```

7. **Create** を選択して issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![issue への Copilot 割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは **[WIP]: Code lacks documentation** のようになります。PR が一覧に表示されない場合は、少し待ってからブラウザーウィンドウを更新してください。
12. 数分後、Copilot が TODO リストを作成します。

> [!NOTE]
> Copilot の TODO リストが PR に表示されるまで、数分かかる場合があります。前述のワークフローを実行して環境を作り、プロジェクトを分析して、問題に取り組む方法を決めています。

13. TODO リストを確認し、Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するには、ウィンドウを更新する必要がある場合があります。

16. 実行中のセッションをスクロールし、Copilot がどのように作業を進めているか確認します。コードを調べて状態を理解し、適切な計画を考え、コードを作成していく過程を確認できます。

作業には数分かかることがあります。Copilot cloud agent の主な目的の 1 つは、タスクを非同期に実行して、ほかの作業に集中できるようにすることです。この機能を活用し、もう 1 つのタスクを Copilot cloud agent に割り当ててから、アプリケーションに機能を追加するコード作成に取り組みます。

## ゲーム詳細ページに関連ゲームのセクションを追加する

GitHub Copilot cloud agent の大きな利点は、作業を分担できることです。デザインチーム向けの関連ゲームのセクションは、実装に時間がかからないとしても、その時間を別の作業に充てられます。Copilot cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択して、空のテンプレートを使います。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の文を入力します。

    ```markdown
    各ゲームの詳細ページに関連ゲームを表示し、ほかのゲームも見つけやすくしたいです。デザインチームは、ユーザー体験を検討して受け入れテストを行いたいと考えています。要件は次のとおりです。

   - `src/lib/` に、対象のゲームを除外して同じカテゴリのほかのゲームを返すデータアクセスヘルパーを追加する
   - そのヘルパーを使う「関連ゲーム」セクションをゲーム詳細ページに表示する
   - 関連ゲームがない場合にも対応する
   - 新しいヘルパーのユニットテストを作成する
   - PR を作成する前に、すべてのテストが成功することを確認する
    ```

7. **Create** を選択して issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![issue への Copilot 割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことを確認できます。

![目の絵文字で Copilot が issue に取り組んでいることを示す画面](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。Copilot cloud agent はソフトウェアエンジニアと同じように作業するので、常に監視する必要はありません。完了後に確認できます。それでは、カスタムエージェントの作成と使用に進みましょう。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を使って issue を割り当て、非同期に実行できることを学びました。技術的負債への対処、新機能の作成、別のフレームワークへのコード移行などを Copilot に任せられます。

この演習では、次の操作を行いました。

- コード生成環境をカスタマイズする
- 操作を安全に行う
- 範囲を明確に定めた issue の重要性を理解する
- Copilot に issue を割り当てる

Copilot cloud agent がバックグラウンドで作業している間に、次はカスタムエージェントを作成して使います。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前の演習で確認したカスタム指示も使います。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
