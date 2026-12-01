---
title: "【2026/11/29 アップデート】AWS Backup で、オンプレミスのサーバーやデータベースも守れるようになった"
emoji: "☁️"
type: "tech"
topics: ["aws", "backup"]
published: false
---

# はじめに

2026/11/29 に発表された「AWS Backup now protects on-premises and self-managed workloads」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-backup-on-premises-self-managed-workloads/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | オンプレミスの物理サーバー・NAS・VMware と、自分で運用している Oracle・SQL Server を、AWS Backup でまとめてバックアップできるようになった |
| **料金** | 従量課金。長期保存はコールドストレージで安くできる（詳細は AWS Backup の料金ページ） |
| **対象** | 週刊AWS によると東京・大阪を含むリージョン（詳細は機能の提供状況のページ） |

:::details そもそも AWS Backup とは？
| 名前 | ひとことで |
|---|---|
| AWS Backup | AWS のいろいろなサービスのバックアップを、1 か所でルールを決めて取れるサービス |
| バックアッププラン | 「毎日何時に取って、何日残す」といったバックアップのルール |
| ボールト | バックアップを保管しておく金庫 |
| Cohesity | データ保護の製品を作っている会社。今回のバックアップアプライアンスはその技術で作られている |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| 守れる対象 | AWS のサービス | オンプレミスの物理サーバー・NAS のファイル共有・VMware の仮想マシン、オンプレミスや AWS 上で自分で運用する Oracle・SQL Server も |
| 仕組み | ― | 仮想のバックアップアプライアンスを手元の環境か VPC に置き、重複排除やデータベースの機能を使ったバックアップを取る |
| 管理 | AWS とオンプレミスで別々 | AWS と同じバックアッププラン・ボールト・セキュリティの設定でまとめて管理 |
| ランサムウェア対策 | ― | 復旧ポイントを論理的にエアギャップ[^airgap]されたボールトにコピーできる |

**どんなときにうれしい？**
クラウドとオンプレミスが混ざった環境で、バックアップの道具やルールが別々になっているのを 1 つにまとめたいとき。

:::message
**確認ポイント**
AWS Backup コンソールからバックアップアプライアンスをダウンロードする画面と、オンプレミスのリソースを登録する流れを見る
キーワード: AWS Backup on-premises, backup appliance, Cohesity, logically air-gapped vault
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
- [AWS Backup now protects on-premises and self-managed workloads](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-backup-on-premises-self-managed-workloads/)

[^airgap]: ネットワーク的に切り離して、ほかの環境から手を出せないようにしておくこと。ランサムウェアでバックアップまで暗号化されるのを防ぐ。
