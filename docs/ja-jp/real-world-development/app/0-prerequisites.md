---
title: "レッスン 0 - 前提条件"
description: "GitHub Copilot app のレッスンに向けて、Node.js をインストールし、テンプレートから Tailspin Toys プロジェクトの自分用コピーを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

GitHub Copilot app は、Copilot と GitHub の中心的な操作場所となるデスクトップアプリです。issue やプルリクエストをすばやく確認でき、GitHub Copilot を使って開発できます。このワークショップではローカル環境で、Astro を使って構築された Tailspin Toys アプリを Copilot app から更新します。始める前に、ローカル環境に Node.js がインストールされていることを確認し、Copilot app をインストールしましょう。

このレッスンでは、次の操作を行います。

- プロジェクトのテストをコンピューターで実行できるように Node.js をインストールします。
- テンプレートから Tailspin Toys プロジェクトのコピーを作成します。

## Node.js をインストールする

いくつかのレッスンでは、エージェントに機能を作成させ、Tailspin Toys のテストスイートをローカルで実行します。プロジェクトで必要なランタイムは **[Node.js][nodejs]** だけです。最新の **LTS** リリースをインストールしてください。

どのプラットフォームでも、公式インストーラーを使うのが最も簡単です。

1. Windows Terminal、macOS のターミナルなど、普段使用するターミナルを開きます。
2. 次のコマンドを実行して、インストール済みの Node.js のバージョンを確認します。

    ```shell
    node --version
    npm --version
    ```

3. 両方のコマンドが成功し、Node.js がプロジェクトの README と `package.json` に記載された要件を満たしている場合は、次のセクションに進みます。

> [!TIP]
> Node.js がインストールされていない場合、または更新が必要な場合にのみ、次の手順を行ってください。

4. [Node.js のダウンロードページ][node-download]を開きます。
5. ご利用のオペレーティングシステム向けの **LTS** ビルドをダウンロードします。
6. インストーラーを実行し、既定の設定をそのまま使用します。Windows では **Add to PATH** を選択したままにします。
7. インストール後、新しいターミナルウィンドウを開きます。
8. 新しいターミナルウィンドウで次のコマンドを実行し、インストールを確認します。

    ```bash
    node --version
    npm --version
    ```

9. インストールされた Node.js と npm のバージョンが表示されます。

> [!IMPORTANT]
> Copilot app のエージェントも `node --version` と `npm --version` を実行できる必要があります。普段使うターミナルで成功しても、アプリから利用できるとは限りません。Node.js のインストール後や PATH の変更後は、アプリを完全に終了して再起動してください。セッション内でコマンドを実行できない場合は、続行する前に[セッション環境のトラブルシューティング手順][session-environment]を確認します。

> [!IMPORTANT]
> 各 worktree でも、E2E チェックに必要なプロジェクトの依存関係と Playwright Chromium を利用できるようにする必要があります。worktree を準備する際は Tailspin Toys リポジトリの README に従い、インストール要求を承認する前に内容を確認してください。

## ラボ用リポジトリを設定する

Tailspin Toys プロジェクトをご自身のコピーで作業します。[テンプレートリポジトリ][template-repository]から作成してください。新しいリポジトリにはラボに必要なファイルがすべて含まれています。アプリをインストールするときに、このリポジトリを接続します。

1. 新しいブラウザーウィンドウで、このラボの GitHub リポジトリ `https://github.com/github-samples/tailspin-toys` に移動します。
2. ラボのリポジトリページで **Use this template** ボタンを選択し、**Create a new repository** を選択して自分用のコピーを作成します。

    ![ドロップダウンから「Create a new repository」を選択した「Use this template」ボタン](../../../_images/app-0-use-template.png)

3. GitHub または Microsoft が主催するイベントでワークショップを受講する場合は、メンターの指示に従ってください。それ以外の場合は、GitHub Copilot を利用できる組織に新しいリポジトリを作成できます。

    ![テンプレートとして github-samples/tailspin-toys を指定し、リポジトリ名を入力した「Create a new repository」フォーム](../../../_images/app-0-create-repository.png)

4. 作成したリポジトリのパス (**organization-or-user-name/repository-name**) をメモしておきます。ラボの後半で使用します。

> [!NOTE]
> テンプレートからリポジトリを作成すると、GitHub issue のバックログも自動的に作成されます。ワークショップではこれらの issue に取り組むため、ご自身で issue を登録する必要はありません。

新しいワークショップテンプレートのコピーを使ってください。リポジトリには指示、アプリケーションコード、テスト、`quality-checks` スキル、既存のキャンバス拡張機能が含まれます。ワークショップ中にスキルをカスタマイズし、QA エージェントを作成します。古いコピーを使用する場合は、必要なファイルが含まれているかメンターに確認してください。

## まとめと次のステップ

準備ができました。このレッスンでは、次のことを行いました。

- コンピューターでプロジェクトのビルドとテストを行うため、Node.js をインストールしました。
- テンプレートから Tailspin Toys リポジトリのコピーを作成しました。

次は [GitHub Copilot app をインストール][next-lesson]し、作成したリポジトリを接続して、ワークスペースを確認します。

## リソース

- [Node.js をダウンロード][node-download]
- [テンプレートからリポジトリを作成する][template-repository]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../1-install-copilot-app/
[nodejs]: https://nodejs.org/
[node-download]: https://nodejs.org/en/download
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[session-environment]: ../3-agent-modes/#issue-からセッションを開始する
