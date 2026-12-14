---
title: "【2026/12/10 アップデート】Aurora DSQL で、好きな時点のデータに戻せるポイントインタイムリカバリ"
emoji: "☁️"
type: "tech"
topics: ["aws", "aurora", "dsql"]
published: false
---

# はじめに

2026/12/10 に発表された「Amazon Aurora DSQL now supports point-in-time recovery」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-point-in-time-recovery/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | Aurora DSQL が、変更を常にバックアップし続け、保持期間内の好きな時点のデータで新しいクラスターを作れるポイントインタイムリカバリ（PITR）に対応した |
| **料金** | 平均のクラスターサイズと保持期間内の書き込み記録（ジャーナル）に応じたストレージ料金と、復元の操作料金がかかる |
| **対象** | Aurora DSQL が使えるすべてのリージョン |

:::details そもそも Aurora DSQL と PITR とは？
| 名前 | ひとことで |
|---|---|
| Amazon Aurora DSQL | サーバーの管理なしで使える、複数リージョンにまたがって動ける PostgreSQL 互換の分散データベース |
| スナップショット | ある瞬間のデータを丸ごと保存したもの。取った瞬間にしか戻せない |
| PITR（ポイントインタイムリカバリ） | 変更を記録し続けておき、期間内の好きな時刻の状態に戻せる仕組み |

スナップショットが「1 日 1 回撮る写真」なら、PITR は「ずっと回し続けている録画」。録画なら、事故の直前の場面まで巻き戻せます。
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| 戻せる時点 | AWS Backup の定期スナップショットの時点だけ。間の書き込みは失われる | 保持期間内なら、ナノ秒単位で時刻を指定できる |
| 保持期間 | − | 1〜35 日で設定 |
| 戻し方 | − | 指定した時点のデータを持つ新しいクラスターができる |

**どんなときにうれしい？**
うっかり `DROP TABLE` してしまった、不具合のあるデプロイでデータが壊れた、クラスターを間違えて消した、といったときに、直前の状態まで戻したいとき。

:::message alert
PITR は最初は無効で、クラスターごとに有効にする必要があります。有効にすると、保持期間に応じたストレージ料金がかかります。
:::

:::message
**確認ポイント**
Aurora DSQL コンソールのクラスター設定で、PITR の有効化と保持期間の項目を探す
キーワード: Aurora DSQL point-in-time recovery, retention window, restore to new cluster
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
- [Amazon Aurora DSQL now supports point-in-time recovery](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-point-in-time-recovery/)
