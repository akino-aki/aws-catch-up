---
title: "【2026/12/7 アップデート】AWS Quick の使われ方を、データセットとダッシュボードで分析できるように"
emoji: "☁️"
type: "tech"
topics: ["aws", "quick"]
published: false
---

# はじめに

2026/12/7 に発表された「AWS Quick introduces usage datasets for organization-wide observability」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-introduces-usage-datasets-organization-wide-observability/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | AWS Quick の利用ログを自分の S3 バケットに出し、「誰がどれだけ使っているか」を 4 つのデータセットとダッシュボードで分析できるようになった |
| **料金** | データセット自体の追加料金の記載はなし。Athena・S3・CloudWatch Logs・SPICE 容量の通常料金がかかる |
| **対象** | Quick の Enterprise / Professional サブスクリプション。Quick が使えるすべてのリージョン |

:::details そもそも AWS Quick とは？
| 名前 | ひとことで |
|---|---|
| AWS Quick | 社内のデータや業務ツールとつないで、チャットやエージェントで調べもの・作業をさせる AI アシスタント |
| SPICE | Quick（旧 QuickSight の流れをくむ）で、分析用のデータを高速に扱うためのメモリ上の保存領域 |
| Kiro | AWS の AI コーディング支援ツール |
| IAM Identity Center | 組織の人のアカウントや所属（部署など）をまとめて管理するサービス |
:::

**今回なにが変わった？**

| 項目 | 内容 |
|---|---|
| 準備 | オープンソースのセットアップスクリプトを実行すると、利用ログが自分の S3 バケットに届くようになる |
| データセット | チャットの利用状況・エージェント時間・フィードバック（回答への評価）・インデックスの使用量の 4 つが作られる |
| 見方 | 毎日更新されるスターターダッシュボード（任意）を見るか、Quick のチャットで自然な言葉で質問する |
| 拡張 | 追加のスクリプトで、Kiro の利用者ごとの活動や、部署・コストセンターなどの所属情報と組み合わせて分析できる |

**どんなときにうれしい？**
AI アシスタントを入れたあと、「本当に使われているのか」「どの部署でよく使われているか」「回答の評価はどうか」を数字で確かめたいとき。

:::message alert
作られたデータは、共有するまでデータセットの所有者しか見られません。また、裏で動く Athena や S3 などの料金は別にかかります。
:::

:::message
**確認ポイント**
GitHub の `aws-samples/sample-amazon-quick-suite-knowledge-hub` の `infrastructure/quick-usage-analytics` にあるセットアップ手順を読む
キーワード: AWS Quick usage datasets, agent hours, Quick and Kiro usage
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
- [AWS Quick introduces usage datasets for organization-wide observability](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-introduces-usage-datasets-organization-wide-observability/)
