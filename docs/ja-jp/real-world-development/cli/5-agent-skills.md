---
title: "レッスン 5 - quality-checks スキルをカスタマイズして使う"
description: "既存の quality-checks スキルを確認し、レポート形式をカスタマイズして、フィルター機能の検証に使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも、さまざまな作業があります。これまでは、コードが動作することを手動で確認し、指示ファイルを使ってコーディング標準に従わせました。テスト、lint、そのほか継続的インテグレーション (CI) の作業にはどう対応すればよいでしょうか。

こうしたタスクには、**エージェントスキル**が適しています。スキルは、テストや lint などの操作をどのように実行するかを Copilot に伝えます。

このレッスンでは、次の操作を行います。

- 既存の `quality-checks` スキルを確認します。
- レポートの形式をカスタマイズします。
- スキルを再読み込みして実行します。

## シナリオ

Tailspin Toys では、ユニットテスト、lint、型チェックに `quality-checks` スキルを使っています。チームは、結果を読みやすくするためにレポートを改善したいと考えています。

## 指示、スクリプト、リソース

エージェントスキルは、再利用可能なタスク指示、実行可能なスクリプト、サポートリソースをまとめたものです。基本的には、スキル名をフォルダー名にし、その中に `SKILL.md` という Markdown ファイルを置きます。Markdown には、スキルの名前と説明を定義するフロントマター、機能の概要、呼び出すタイミングのガイダンスを記載します。必要に応じて、スクリプトやほかのリソースを含むサブフォルダーも追加できます。

> [!NOTE]
> スキルに追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` スキルは、プロジェクトにある既存のコマンドを使うため、`SKILL.md` だけで構成されています。

スキルはプロジェクトの `.github/skills` フォルダーに配置するとチームで共有、再利用でき、ユーザーのスキルフォルダー `~/.copilot/skills` に配置するとユーザー共通で使えます。

## スキルを確認する

Tailspin Toys のチームがユニットテスト、lint、型チェックを実行するために作成した `quality-checks` スキルを確認しましょう。

1. Codespace に戻り、Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 冒頭の `name` と `description` を読みます。説明によって、Copilot がスキルを呼び出すタイミングを判断することに注目してください。
3. 指示を読み、テストと lint の進め方がどのように示されているか確認します。
4. まだ **Results output formatting** セクションが含まれていないことを確認します。

## 変更を加える前にスキルを実行する

Copilot にスキルの 3 つのチェックを実行してもらいましょう。

1. Interactive モードでフィルタリングの会話に戻ります。
2. 次のプロンプトを送信します。

   ```plaintext
   quality-checks スキルを使い、ユニットテスト、lint、型チェックを実行してください。
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

どのコマンドを実行し、成功したか、失敗したか、ブロックされたか、ツールが何を報告したかが分かるレポートにしましょう。スキルを更新します。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新したスキルを実行する

スキルを更新したので、Copilot に新しいレポートを作成してもらいます。Copilot CLI では、会話を再起動せずに編集したスキルを再読み込みできます。

1. 次のコマンドを入力します。

   ```plaintext
   /skills reload
   ```

2. 最初と**同じプロンプト**を使います。

   ```plaintext
   quality-checks スキルを使い、ユニットテスト、lint、型チェックを実行してください。
   ```

3. 最初のレポートと比べながら、最後に表示されるレポートを確認します。

## まとめと次のステップ

既存のエージェントスキルをカスタマイズして使いました。このレッスンでは、次の操作を行いました。

- ユニットテスト、lint、型チェック向けの `quality-checks` スキルを確認しました。
- レポート形式をカスタマイズしました。
- スキルを再読み込みして実行しました。

この変更は、フィルター機能の PR に含めます。次は [Playwright MCP サーバー][next-lesson]を通じて、Copilot がサイトを直接操作できるようにします。

## スキルの例

次のコミュニティの例は参考資料です。演習に含まれる追加作業ではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューションのワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図とエクスポートスクリプト: `drawio`][drawio-example]
- [ブラウザーテスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
