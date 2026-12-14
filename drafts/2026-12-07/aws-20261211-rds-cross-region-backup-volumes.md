---
title: "【2026/12/11 アップデート】RDS for SQL Server・Oracle の大容量構成でも別リージョンに自動バックアップ"
emoji: "☁️"
type: "tech"
topics: ["aws", "rds", "oracle"]
published: false
---

# はじめに

2026/12/11 に発表された「Amazon RDS for SQL Server and Oracle now support cross-Region automated backups on additional storage volumes」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-additional-storage-volumes-cross-region-automated-backup/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | ボリュームを追加して容量を広げた RDS for SQL Server / Oracle でも、自動バックアップを別のリージョンへ自動でコピーできるようになった |
| **料金** | What's New には記載なし |
| **対象** | クロスリージョン自動バックアップに対応した、すべての商用リージョンと GovCloud (US) リージョン |

:::details そもそも「追加ストレージボリューム」と「クロスリージョン自動バックアップ」とは？
| 名前 | ひとことで |
|---|---|
| 追加ストレージボリューム | RDS のインスタンスにボリュームを最大 3 つ足して、容量を最大 256 TiB まで広げる機能 |
| 自動バックアップ | RDS が毎日のスナップショットと、変更の記録（トランザクションログ）を自動で取ってくれる仕組み |
| クロスリージョン自動バックアップ | その自動バックアップを、別のリージョンにも自動でコピーしておく機能 |
| RPO | 障害が起きたとき、どれくらい前までのデータなら失ってもよいかの目標 |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| 追加ボリュームを使うインスタンス | クロスリージョン自動バックアップを使えなかった | 使えるようになった |
| コピーされるもの | − | 自動スナップショットとトランザクションログ。用意ができ次第、転送先のリージョンへ |
| 復旧 | − | トランザクションログがこまめに送られるので、数分前までの状態に、転送先のリージョンで復元できる |

**どんなときにうれしい？**
数十 TiB を超えるような大きなデータベースでも、東京リージョン全体の障害に備えて、大阪などにバックアップを持っておきたいとき。

:::message
**確認ポイント**
RDS コンソールのインスタンスの「メンテナンスとバックアップ」で、別リージョンへのバックアップのレプリケーション設定を見る
キーワード: RDS cross-Region automated backups, additional storage volumes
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
- [Amazon RDS for SQL Server and Oracle now support cross-Region automated backups on additional storage volumes](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-additional-storage-volumes-cross-region-automated-backup/)
