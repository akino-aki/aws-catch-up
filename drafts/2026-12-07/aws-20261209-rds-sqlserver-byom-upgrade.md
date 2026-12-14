---
title: "【2026/12/9 アップデート】RDS for SQL Server の自前ライセンス環境で、作り直さずにバージョンアップ"
emoji: "☁️"
type: "tech"
topics: ["aws", "rds", "sqlserver"]
published: false
---

# はじめに

2026/12/9 に発表された「Amazon RDS for SQL Server supports BYOM major version upgrade and Developer Edition snapshot restore」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/rds-sql-server-byom-and-developer-edition-enhancements/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | 自前のライセンスで使う SQL Server（BYOM）がメジャーバージョンアップに対応し、さらにエディションをまたいだスナップショットの復元ができるようになった |
| **料金** | What's New には記載なし。RDS for SQL Server の料金ページを参照 |
| **対象** | BYOM と Developer Edition が使えるすべてのリージョン（GovCloud (US) を含む） |

:::details そもそも RDS for SQL Server のエディションとは？
| 名前 | ひとことで |
|---|---|
| Amazon RDS for SQL Server | Microsoft SQL Server を、AWS が管理するデータベースとして使えるサービス |
| License Included | SQL Server のライセンス料が RDS の料金に含まれている使い方 |
| BYOM（Bring Your Own Media） | 自分で持っている SQL Server のライセンスとインストールメディアを持ち込んで使う方法[^byom] |
| Developer Edition | 開発・テスト専用の無償エディション。本番には使えない |
| スナップショット | ある時点のデータベースを丸ごと保存したもの。ここから新しいインスタンスを復元できる |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| BYOM のメジャーバージョンアップ | インスタンスを作り直す必要があった | 既存のインスタンスのまま上げられる（例: 2019 → 2022） |
| License Included → Developer | 復元できなかった | Standard / Enterprise のスナップショットを Developer Edition に復元できる |
| Developer → BYOM | 復元できなかった | Developer Edition のスナップショットを BYOM の Standard / Enterprise に復元できる |

**どんなときにうれしい？**
本番のデータベースを、ライセンス料のかからない Developer Edition に複製して、開発やテストで安く使いたいとき。逆に、Developer Edition で作り込んだものを、自前ライセンスの本番環境にそのまま持っていきたいとき。

:::message
**確認ポイント**
RDS コンソールでスナップショットを選び、「復元」の画面でエディションの選択肢を見る
キーワード: Bring Your Own Media for Amazon RDS for SQL Server, SQL Server Developer Edition on RDS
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
- [Amazon RDS for SQL Server supports BYOM major version upgrade and Developer Edition snapshot restore](https://aws.amazon.com/about-aws/whats-new/2026/11/rds-sql-server-byom-and-developer-edition-enhancements/)

[^byom]: Microsoft の License Mobility という仕組みを使って、手持ちのライセンスをクラウドに持ち込む。
