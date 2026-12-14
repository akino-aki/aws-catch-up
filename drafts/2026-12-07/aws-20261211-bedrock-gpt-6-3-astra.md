---
title: "【2026/12/11 アップデート】OpenAI の新しい主力モデル GPT-6.3 Astra が Bedrock で使えるように"
emoji: "☁️"
type: "tech"
topics: ["aws", "bedrock", "openai"]
published: false
---

# はじめに

2026/12/11 に発表された「OpenAI GPT-6.3 Astra is generally available on Amazon Bedrock」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/12/openai-gpt-6-3-astra-on-amazon-bedrock/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | OpenAI の新しい主力モデル GPT-6.3 Astra（GPT-6.2 Astra の後継）が、Amazon Bedrock で正式に使えるようになった |
| **料金** | What's New には記載なし。Bedrock の料金ページを参照 |
| **対象** | What's New にはリージョンの記載なし。Bedrock ドキュメントのモデルカードで確認する |

:::details そもそも Amazon Bedrock とは？
| 名前 | ひとことで |
|---|---|
| Amazon Bedrock | いろいろな会社の生成 AI モデルを、API で呼び出して使えるサービス |
| コンテキストウィンドウ | モデルが一度に読める文章の量。大きいほど長い資料やたくさんのコードを渡せる |
| トークン | モデルが文章を数える単位。料金もトークン数で決まることが多い |

Bedrock 経由で使うと、IAM でのアクセス管理や、呼び出しの記録・監視といった AWS の仕組みを、そのまま当てはめられます。
:::

**今回なにが変わった？**

| 項目 | 内容 |
|---|---|
| 得意分野 | 複雑なコーディング、ビジュアルデザイン、エンジニアリング、金融・法務・税務・データ分析などの専門的な仕事 |
| 特長 | 修正を重ねても文脈を保ち、細かい指示や手直しが少なくて済むとされる。トークンの使い方が効率的で、1 つの作業あたりのコストを下げられるとされる |
| 規模 | 週刊AWS の紹介では、コンテキストウィンドウ 1,050,000 トークン・最大出力 130,000 トークン |
| 使い方 | Bedrock コンソール、または Bedrock の API から |

**どんなときにうれしい？**
大きなコードベースを読み解かせたり、食い違う資料を突き合わせて報告書を作らせたりと、長くて込み入った作業を AI に任せたいとき。

:::message
**確認ポイント**
Bedrock ドキュメントの GPT-6.3 Astra のモデルカードで、対応リージョン・API・推論プロファイルを見る
キーワード: GPT-6.3 Astra, Amazon Bedrock model card, Bedrock pricing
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
- [OpenAI GPT-6.3 Astra is generally available on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-gpt-6-3-astra-on-amazon-bedrock/)
