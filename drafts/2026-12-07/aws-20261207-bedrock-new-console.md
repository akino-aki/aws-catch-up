---
title: "【2026/12/7 アップデート】Amazon Bedrock のコンソールが、モデル選びから監視まで一続きの画面に"
emoji: "☁️"
type: "tech"
topics: ["aws", "bedrock"]
published: false
---

# はじめに

2026/12/7 に発表された「Introducing the new Amazon Bedrock console」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-new-console-runtime/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | bedrock-runtime エンドポイント向けに作り直された新しいコンソールが登場し、モデル探し・試し打ち・API 接続・使用量の監視を 1 つの流れで行えるようになった |
| **料金** | What's New には記載なし（コンソール自体の料金の話はない） |
| **対象** | すべての AWS 商用リージョン |

:::details そもそも Amazon Bedrock とは？
| 名前 | ひとことで |
|---|---|
| Amazon Bedrock | いろいろな会社の生成 AI モデルを、API で呼び出して使えるサービス |
| モデルカタログ | 使えるモデルの一覧。各社の最先端モデルや、重みが公開されたモデルを探せる |
| Workbench | コードを書く前に、画面上でモデルどうしを比べて試せる場所 |
| Converse API / InvokeModel API | Bedrock 独自の、モデルを呼び出すための API |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| 画面の作り | 機能ごとに画面が分かれていた | 「探す → 比べる → つなぐ → 見守る」が一続きになった |
| アプリからの接続 | Bedrock の API が中心 | Anthropic 互換・OpenAI 互換の API も含めて、接続方法を選べる |
| 監視 | − | ダッシュボードでアカウント全体の使用量を見られる。呼び出しログを有効にすれば、より詳しく記録できる |

**どんなときにうれしい？**
「どのモデルを使えばいいか」をまず画面で比べてみて、決まったらそのまま API のつなぎ方を確認したいとき。生成 AI を触り始めたばかりの人の入口としても使いやすくなりそう。

:::message
**確認ポイント**
新しいコンソール（`bedrock-runtime` の画面）で、モデルカタログ・Workbench・ダッシュボードを順に見る
キーワード: new Amazon Bedrock console, model catalog, Workbench, model invocation logging
:::

# ✍️ 自分の調査・勉強結果

<!-- ここに自分で調べたこと・試したことを書く -->

<!--
## まとめ

- 分かったことを 3〜5 個の箇条書きで（途中の感想を並べ直すだけでよい）
- 試せなかったこと・まだ確かめていないことがあれば、最後に 1 行
-->

# 参考

- [週刊AWS – 2026/12/7週](https://aws.amazon.com/jp/blogs/news/aws-weekly-20261207/)
- [Introducing the new Amazon Bedrock console](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-new-console-runtime/)
