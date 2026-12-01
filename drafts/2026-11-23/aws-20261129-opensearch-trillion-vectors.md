---
title: "【2026/11/29 アップデート】OpenSearch Service で、兆単位のベクトルを 1 つのドメインで検索できるようになった"
emoji: "☁️"
type: "tech"
topics: ["aws", "opensearch", "vectorsearch"]
published: false
---

# はじめに

2026/11/29 に発表された「Amazon OpenSearch Service now supports trillion-scale vector search with fast, accurate results」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/opensearch-trillion-scale-vectors/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | 1 つのドメインに兆単位のベクトルを保存・検索できるようになった。コストを抑えたベクトルストレージで、既定の設定よりベクトルあたり 40 倍以上安い |
| **料金** | What's New に料金の記載なし（OI2 インスタンスなどの通常の料金） |
| **対象** | OpenSearch 3.9 以降。コスト最適化されたベクトルストレージは東京を含む 12 リージョン |

:::details そもそも ベクトル検索とは？
| 名前 | ひとことで |
|---|---|
| ベクトル | 文章や画像の「意味」を数字の並びで表したもの。意味が近いほど数字も近くなる |
| ベクトル検索 | 数字の近さで「意味が似ているもの」を探す検索。生成 AI の RAG などで使う |
| Amazon OpenSearch Service | 全文検索やベクトル検索ができる OpenSearch を、AWS が運用してくれるサービス |
| ホット層 / ウォーム層 | よく検索するデータを置く速い場所 / あまり使わないデータを置く安い場所 |
:::

**今回なにが変わった？**

| 項目 | 内容 |
|---|---|
| 規模 | 1 つのドメインで兆単位のベクトルを扱える |
| 性能 | ホットデータで p90[^p90] レイテンシー 25 ms 未満、リコール[^recall] 90% 以上 |
| データの置き方 | よく検索するものはホット層、残りは低コストの書き込み可能なウォーム層（OI2）に置いたまま検索・書き込みできる |
| 安くする工夫 | half_float で 32 ビットの半分の容量、OI2 のノードはローカルキャッシュの 5 倍のデータを扱える、1 ビットの圧縮表現と再スコアリング、使う部分だけ読み込む検索、GPU によるインデックス作成 |

**どんなときにうれしい？**
AI エージェントの会話やツールの結果をどんどんベクトルにして溜めていくと、件数が数十億から数千億へと増えていきます。コストのために古いデータを消さなくても、全部を検索対象にしたまま使い続けられます。

:::message alert
使うには、OpenSearch 3.9 で OI2 インスタンスを使ったドメインを作る必要があります。
:::

:::message
**確認ポイント**
OpenSearch Service コンソールでドメインを作るとき、バージョン 3.9 と OI2 インスタンスを選べるかを見る
キーワード: OpenSearch cost-optimized vector storage, OI2, half_float
:::

# ✍️ 自分の調査・勉強結果

<!-- ここに自分で調べたこと・試したことを書く -->

<!--
## まとめ

- 分かったことを 3〜5 個の箇条書きで（途中の感想を並べ直すだけでよい）
- 試せなかったこと・まだ確かめていないことがあれば、最後に 1 行
-->

# 参考

- [週刊AWS – 2026/11/23週](https://aws.amazon.com/jp/blogs/news/aws-weekly-20261123/)
- [Amazon OpenSearch Service now supports trillion-scale vector search with fast, accurate results](https://aws.amazon.com/about-aws/whats-new/2026/11/opensearch-trillion-scale-vectors/)

[^recall]: 本当に近いベクトルのうち、検索結果に含まれた割合。高いほど取りこぼしが少ない。
[^p90]: リクエストを速い順に並べたとき、90% がこの時間内に終わるという値。
