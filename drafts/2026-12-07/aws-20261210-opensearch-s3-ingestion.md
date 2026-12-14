---
title: "【2026/12/10 アップデート】OpenSearch Service に、S3 の JSON をパイプラインなしで取り込めるように"
emoji: "☁️"
type: "tech"
topics: ["aws", "opensearch", "s3"]
published: false
---

# はじめに

2026/12/10 に発表された「Amazon OpenSearch Service supports intelligent ingestion of structured data from Amazon S3」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-opensearch-intelligent-ingestion-domain-structured-data-s3/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | OpenSearch Service のドメインに、S3 上の JSON データを、取り込み用のパイプラインを作らずにコンソールや 1 回の API 呼び出しで取り込めるようになった |
| **料金** | What's New には記載なし |
| **対象** | バージニア北部・オハイオ・オレゴン・アイルランド・フランクフルト・ストックホルム・東京の 7 リージョン |

:::details そもそも OpenSearch Service とは？
| 名前 | ひとことで |
|---|---|
| Amazon OpenSearch Service | 大量のデータから素早く検索・集計できる検索エンジンを、AWS が管理してくれるサービス |
| ドメイン | OpenSearch Service で作る、検索エンジンの 1 つのまとまり（クラスター） |
| インデックス | 検索しやすいように整理してしまっておく、データの入れ物 |
| 取り込みパイプライン | データを読み込んで整形し、インデックスに入れる仕組み。これまでは自分で用意して動かす必要があった |
| スパースベクトル | 文章の意味を、多くの単語ごとの重みで表したもの。意味が近い文章を探す「セマンティック検索」に使う |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| S3 からの取り込み | パイプラインを作って運用する必要があった | ドメインの「Ingestion」タブから、バケットを指定して始めるだけ |
| 取り込み方 | − | 既存データを一括で入れる「取り込みジョブ」と、S3 に新しいデータが来るたびに同期する「取り込みストリーム」 |
| 検索 | キーワード検索のために別途準備 | 取り込み時にスパースベクトルを自動で作れば、キーワード検索とセマンティック検索の両方に使える |

**どんなときにうれしい？**
S3 にためているログや商品データの JSON を、手軽に検索できるようにしたいとき。パイプラインを作るほどではない、小さめの用途で試したいとき。

:::message alert
対応する形式は JSON・NDJSON・JSON 配列だけです。処理はドメインのインスタンスの能力の範囲で行われるので、大量に取り込むと検索の性能に影響するかもしれません。
:::

:::message
**確認ポイント**
OpenSearch Service コンソールでドメインを開き、「Ingestion」タブを見る
キーワード: OpenSearch intelligent ingestion, ingestion job, ingestion stream, automatic semantic enrichment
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
- [Amazon OpenSearch Service supports intelligent ingestion of structured data from Amazon S3](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-opensearch-intelligent-ingestion-domain-structured-data-s3/)
