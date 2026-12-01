---
title: "【2026/11/25 アップデート】IoT Core のクォータと使用量を Service Quotas で見られるようになった"
emoji: "☁️"
type: "tech"
topics: ["aws", "iot"]
published: false
---

# はじめに

2026/11/25 に発表された「AWS IoT Core quotas and usage are now visible in AWS Service Quotas console」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iot-core-quota-usage-monitoring/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | IoT Core のよく使われるクォータと現在の使用量が、Service Quotas コンソールで見られるようになった |
| **料金** | 追加料金なし |
| **対象** | What's New にリージョンの記載なし |

:::details そもそも IoT Core と Service Quotas とは？
| 名前 | ひとことで |
|---|---|
| AWS IoT Core | たくさんの IoT デバイスを安全にクラウドへつなぎ、データを AWS のサービスへ流すためのサービス |
| クォータ | 「1 秒あたり何回まで」のような、使える量の上限 |
| AWS Service Quotas | AWS のサービスのクォータを一覧し、引き上げを申請できるサービス |
| スロットリング | 上限を超えたリクエストが断られること |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| 使用率の確認 | Service Quotas に出ておらず、AWS サポートに問い合わせる必要があった | Service Quotas コンソールで、クォータと現在の使用量を確認できる |
| 対象の API | ― | デバイスのメッセージング（データプレーン[^dataplane]）とリソース管理（コントロールプレーン）の両方 |
| 通知 | ― | CloudWatch の使用状況メトリクスで、上限に近づいたらアラームを出せる |

**どんなときにうれしい？**
デバイスの台数が増えていくときに、断られる前に気づいて、余裕をもってクォータの引き上げを申請できます。

:::message
**確認ポイント**
Service Quotas コンソールで AWS IoT Core を選び、クォータと使用量が並ぶ画面を見る
キーワード: AWS IoT Core quotas, Service Quotas, CloudWatch usage metrics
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
- [AWS IoT Core quotas and usage are now visible in AWS Service Quotas console](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iot-core-quota-usage-monitoring/)

[^dataplane]: データプレーンは実際のデータのやりとり（デバイスのメッセージの送受信など）、コントロールプレーンは設定や管理の操作（デバイスの登録など）のこと。
