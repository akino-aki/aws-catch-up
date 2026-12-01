---
title: "【2026/11/29 アップデート】S3 Tables の Iceberg テーブルに、API で行を直接書き込めるようになった"
emoji: "☁️"
type: "tech"
topics: ["aws", "s3", "iceberg"]
published: false
---

# はじめに

2026/11/29 に発表された「Amazon S3 Tables now support writing rows directly into Apache Iceberg tables at up to 80% lower cost」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-tables-direct-streaming-ingestion/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | 新しい PutRows API で、Apache Iceberg[^iceberg] のテーブルに行を直接書き込めるようになった。取り込み用の基盤を用意しなくてよい |
| **料金** | PutRows で書き込んだデータの量（週刊AWS によると圧縮前）に応じた料金と、テーブルのストレージ・モニタリング・メンテナンスの料金 |
| **対象** | 週刊AWS によると東京・大阪を含む 20 リージョン（詳細は PutRows のドキュメント） |

:::details そもそも S3 Tables とは？
| 名前 | ひとことで |
|---|---|
| Amazon S3 Tables | Iceberg のテーブルを S3 に置いて、メンテナンスまで面倒を見てくれる仕組み |
| Parquet | 分析に向いた、列ごとにまとめて保存するファイル形式 |
| Avro OCF | データとスキーマを一緒に持つ、行ごとのファイル形式 |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| ストリーミングで Iceberg に入れる | マイクロバッチの処理・コンパクション[^compaction]・形式の変換を自分で用意 | PutRows API を呼ぶだけ。S3 Tables がスキーマで検証し、Parquet で書き、自動でコンパクションする |
| 複数のクライアント | 書き込みの調整が必要 | いくつでも同時に同じテーブルへ書け、調整は不要 |
| データの形式 | ― | JSON か Avro OCF で送る |
| クエリできるまで | ― | 受け付けてから約 1 分 |
| コスト | ― | 自分でストリーミング取り込みを作る場合と比べて最大 80% 安い |

**どんなときにうれしい？**
クリックストリーム、アプリのログ、IoT のイベントなどを、Athena・Redshift・Spark・DuckDB でほぼリアルタイムに分析したいけれど、Kinesis や Flink などの取り込みの仕組みは持ちたくないとき。

:::message
**確認ポイント**
S3 Tables の PutRows のドキュメントで、対応リージョンと API の使い方を見る。S3 の料金ページで PutRows の料金も確認する
キーワード: S3 Tables PutRows, direct streaming ingestion, Apache Iceberg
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
- [Amazon S3 Tables now support writing rows directly into Apache Iceberg tables at up to 80% lower cost](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-tables-direct-streaming-ingestion/)

[^iceberg]: 大量のデータをファイルとして置きつつ、データベースのテーブルのように扱えるようにするためのオープンな形式。
[^compaction]: 細かく分かれた小さなファイルを、大きなファイルにまとめ直すこと。小さなファイルが多いと検索が遅くなる。
