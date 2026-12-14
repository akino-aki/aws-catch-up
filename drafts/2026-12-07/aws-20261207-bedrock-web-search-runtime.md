---
title: "【2026/12/7 アップデート】Bedrock の Web Search が bedrock-runtime の GPT でも使える"
emoji: "☁️"
type: "tech"
topics: ["aws", "bedrock", "openai"]
published: false
---

# はじめに

2026/12/7 に発表された「Web Search on Amazon Bedrock now available for OpenAI GPT models on the bedrock-runtime endpoint」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-web-search-runtime/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | モデルに Web 検索をさせて、その結果をもとに答えさせる組み込みツール「Web Search」が、bedrock-runtime エンドポイントの OpenAI GPT モデルでも使えるようになった |
| **料金** | What's New には金額の記載なし。Bedrock の料金ページを参照 |
| **対象** | US と Global のクロスリージョン推論プロファイル経由。対応言語は英語・スペイン語・フランス語・ドイツ語・イタリア語・日本語 |

:::details そもそも Bedrock の Web Search とは？
| 名前 | ひとことで |
|---|---|
| Web Search | モデルが回答する前に、AWS が運用する検索インデックスを調べて、出典付きで答えられるようにする組み込みツール |
| Web グラウンディング | 回答の根拠を Web 上の最新情報に置くこと。モデルが学習していない新しい話題にも答えやすくなる |
| bedrock-runtime / bedrock-mantle | Bedrock のモデルを呼び出すための API の入口（エンドポイント）。用途や対応 API の違いで複数ある |

検索は AWS の中で完結し、ページそのものではなく要点の抜き出し（スニペット）が返るため、モデルに渡す文章量を抑えられるとされています。
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| 使えるエンドポイント | bedrock-mantle だけ | bedrock-runtime でも使える。既存のアプリの入口を変えずに足せる |
| 使い方 | − | OpenAI Responses API のリクエストにツールを 1 つ足すだけ。ドメインの絞り込みや利用者の位置の指定もできる |
| ログなど | − | 認可・ツールの実行・CloudTrail のログは呼び出し元のリージョンにとどまる |

**どんなときにうれしい？**
すでに bedrock-runtime で GPT モデルを使ったチャットを作っていて、「今日のニュース」のような新しい情報にも出典付きで答えさせたいとき。

:::message alert
推論は、選んだ推論プロファイルが許す範囲のリージョンで行われます。US か Global のプロファイルが前提なので、日本国内だけで処理したい用途には合いません。
:::

:::message
**確認ポイント**
Amazon Bedrock ユーザーガイドの Web Search のページで、ツールの指定方法と対応モデルを見る
キーワード: Web Search on Amazon Bedrock, bedrock-runtime, OpenAI Responses API, web grounding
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
- [Web Search on Amazon Bedrock now available for OpenAI GPT models on the bedrock-runtime endpoint](https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-web-search-runtime/)
