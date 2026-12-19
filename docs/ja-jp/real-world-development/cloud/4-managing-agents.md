---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、Copilot cloud agent にユーザー体験の改善や機能追加を目的とする 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、これらのタスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。github.com の[エージェントページ][agents-page]では、オープンなプルリクエスト (PR) があるすべてのエージェントタスクを確認できます。実行内容を調べたり、進行中のセッションに追加の指示を出したりできます。

このレッスンでは、次の操作を行います。

- エージェントページで cloud agent のタスクを監視します。
- 進行中のセッションに追加機能を依頼します。

## シナリオ

ハイコントラストモードの作成をエージェントに依頼した後、チームはライトモードも追加するよい機会だと考えました。サイトのスタイル更新と切り替え機能にすでに取り組んでいるため、ライトモードも含めるのが合理的です。エージェントに追加で指示し、ハイコントラストとライトモードの両方を実装してもらいましょう。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メインペインと左ペインのタスクリストを確認します。割り当てたタスクの中に、次の項目が表示されます。
   - コードベースのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトにハイコントラストモードを追加する。
3. 実行中のタスクを選択し、Copilot が実行した操作を確認します。次のような操作が含まれます。
   - リポジトリのコードをチェックアウトする。
   - Copilot の作業環境を作成する。
   - MCP サーバーを設定する。
   - 割り当てられたタスクを完了するための各種作業を行う。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側の PR ペインも確認します。PR と変更されたファイルを確認し、進行状況を監視できます。

## cloud agent に追加の指示を出す

現在実行中のタスクを確認できたので、ハイコントラストモードの作業中にライトモードの切り替えも追加するよう Copilot に依頼します。

1. ハイコントラストモードを追加するセッションを選択します。エージェントがセットアップを完了し、作業を開始したことが表示されるまで数分待ちます。

    ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェントページで作業中の Copilot に追加指示を出すダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

3. <kbd>Enter</kbd> を押してプロンプトを送信します。
4. Copilot がプロンプトを受け取り、作業に反映したことを確認します。

## Copilot の作業を待つ

更新されたタスクに Copilot が取り組み始めます。メッセージを送信した時点で進めていた手順を終えると、新しい依頼が作業の流れに反映されます。

これまでと同様に完了には数分かかります。その間、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot agents ページを使って、GitHub Copilot cloud agent のタスクを監視し、指示する方法を学びました。ここでは、進行中と完了済みのタスクを追跡し、作業を確認し、進行中のタスクの範囲や指示を変更できます。

このレッスンでは、次の操作を行いました。

- Mission control とエージェントページを使って cloud agent のタスクを監視しました。
- 進行中のセッションに追加機能を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、Copilot が作成したプルリクエストを[反復して改善する][next-lesson]方法を確認しましょう。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
