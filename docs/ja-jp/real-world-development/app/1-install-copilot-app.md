---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースの使い方と簡単なチャットを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント主導の開発に使うデスクトップアプリケーションです。GitHub Copilot CLI を基盤として GitHub とネイティブに連携するため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。それぞれ独立したワークスペースで複数のエージェントを並行して動かし、作業を振り分けるワークフローに適しています。Node.js のインストールとプロジェクトの準備ができたので、次はアプリをインストールしてリポジトリを接続します。

このレッスンでは、次の操作を行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub リポジトリからプロジェクトをアプリに追加します。
- テンプレートから用意されたバックログなど、ワークスペースの使い方を確認します。
- アプリについて簡単なチャットで質問します。

## シナリオ

チームでは、増え続けるバックログに対応するために AI エージェントを導入しています。Copilot app を使うと、issue に取り組み、エージェントを実行し、変更をレビューして、プルリクエストをマージするまでの作業を 1 か所で行えます。このレッスンでは、アプリをインストールしてリポジトリを接続し、プロジェクトについての会話を始める方法を学びます。

> [!NOTE]
> 対象の Copilot プランが必要です。Copilot Free、Copilot Student、有料プラン (Pro、Pro+、Business、Enterprise) が利用できます。Copilot Business または Copilot Enterprise の場合、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。

## GitHub Copilot app をインストールして設定する

GitHub Copilot app を使うには、まずアプリをインストールします。Windows、macOS、Linux 版が用意されています。アプリをインストールして認証し、Tailspin Toys リポジトリを追加しましょう。

1. ブラウザーで [GitHub Copilot app のランディングページ][download-app]を開きます。
2. ご利用のプラットフォーム向けのアプリをダウンロードし、ランディングページの手順に従ってインストールします。
3. インストール後、アプリを開きます。
4. **Sign in to GitHub** を選択し、GitHub.com または GHE.com アカウントでサインインする手順に従います。データ所在地に対応する GitHub Enterprise Cloud を使う場合は、**GitHub Enterprise Cloud** を選択し、求められたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を使う場合は、先にクラウドアカウントでオンボーディングを完了します。その後、**Settings** を開き、**Accounts**、**Add account** の順に選択して、**GitHub Enterprise Server** を選びます。[Enterprise Server のサインインガイド][ghes-sign-in]に従い、ブラウザーでアプリを認証します。

5. オンボーディング中にリポジトリを選択する画面が表示されたら、テンプレートから作成した Tailspin Toys リポジトリを選択します。リポジトリの選択をスキップし、オンボーディング後にプロジェクトを追加することもできます。
6. プロンプトが表示されたらテーマを選び、オンボーディングを完了します。
7. サイドバーの **Sessions** にリポジトリが表示されているか確認します。すでに表示されている場合は、再度追加する必要はありません。
8. リポジトリがまだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選択します。前提条件のレッスンで記録した所有者とリポジトリ名を入力します。
9. リポジトリがサイドバーに表示されることを確認します。このワークショップのレイアウトでは、`tailspin-toys` などのリポジトリフォルダーが **Sessions** の下にまとまり、その下に個々のセッションが表示されます。

## ワークスペースの使い方を確認する

プロジェクトを接続したら、アプリ内の場所を確認しましょう。サイドバーには、いくつかの領域があります。

- **New** — Copilot との新しいチャットセッションを開始できます。
- **Pull requests** — GitHub とネイティブに連携したプルリクエストを表示します。アプリを離れずに PR の一覧表示や絞り込み、CI 状態の確認、レビューができます。
- **Issues** — 同様に連携した issue を表示します。一覧を確認、絞り込み、issue からセッションを開始できます。
- **Automations** — スケジュールまたはオンデマンドで実行するエージェントタスクを保存します。ToDo リストや定期的なメンテナンスなど、面倒な作業を任せるのに便利です。ワークショップでは別の演習ではなく、まとめの次のステップとして紹介します。
- **Customize** — MCP サーバー、プラグイン、スキルなどを使って Copilot app の機能を追加します。後で Playwright MCP を設定するときに使います。
- **Chats** — 独自のブランチやワークスペースを必要としない質問やブレインストーミング向けの軽い会話です。最初のチャットを始めると表示されます。表示されない場合は、**Sessions** の横にある **+** を選択してチャットを開始してください。
- **Sessions** — リポジトリのフォルダーと、その中のエージェントセッションをまとめます。`tailspin-toys` などのリポジトリ名を選択するとリポジトリのビューを開き、その下のセッションを選択すると会話に戻ります。各セッションは独立したワークスペースで実行されるため、変更を競合させずに複数のセッションを同時に実行できます。最初のセッションは星評価を追加するときに開始します。

ワークショップを進めながら、ワークスペースをさらに確認していきます。

> [!TIP]
> 操作方法が分からない場合や、実現できるか分からない場合は、Copilot に質問してください。手順を案内してもらえます。

### 用意されたバックログを確認する

バックログのないプロジェクトはほとんどありません。Tailspin Toys も同様です。テンプレートを作成したときに用意されたバックログを確認しましょう。

1. サイドバーの **Sessions** で Tailspin Toys のリポジトリフォルダーを選択します。その下にある個別のセッションではありません。次に、リポジトリ上部のナビゲーションで **Issues** を選択します。
2. issue 番号を前提とせず、タイトルを見て次の issue を探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. issue を選択して詳細を読みます。各 issue からエージェントセッションを開始できます。最初の小さな変更を終えた後で、フィルタリング issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧には、Copilot app に追加したリポジトリの項目だけが自動的に表示されます。ほかのリポジトリの作業項目を確認したい場合は、そのリポジトリをアプリに追加します。

## 簡単なチャットを試す

アプリの使い方を知るには、アプリ自体について質問するのが便利です。**Quick chat** を使うと、ブランチや worktree を作成せずに質問やブレインストーミングができます。セッションを作成せずに、すばやく質問したい場合に適しています。

1. サイドバーで **Chats** の横にある **+** を選択し、新しいチャットを開始します。**Chats** がまだ表示されない場合は、**Sessions** の横にある **+** を選択して最初のチャットを開始します。開始後に **Chats** が表示されます。
2. アプリのセッションの仕組みについて、次のように質問します。

   ```plaintext
   GitHub Copilot app では、worktree をどのように使いますか？
   ```

3. 会話ビューで回答を確認します。各セッションが独立した git worktree で実行されるため、複数のエージェントを同時に動かしても変更が競合しないことが分かります。会話は続けることも、いつでも新しく始めることもできます。

## まとめと次のステップ

GitHub Copilot app をインストールしてプロジェクトを接続し、ワークスペースを確認しました。次のことを学びました。

- アプリをインストールして GitHub にサインインする
- GitHub リポジトリからプロジェクトを追加する
- ワークスペースの使い方を確認し、**Issues** で用意されたバックログを探す
- Quick chat で簡単な質問をする

次は[最初のエージェントセッションを開始][next-lesson]し、ゲームカードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app を使い始める][getting-started]
- [GitHub Copilot app でエージェントセッションを操作する][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
