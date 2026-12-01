---
title: "【2026/11/23 アップデート】組織内の API を自動で見つけて、AWS WAF で守れるようになった"
emoji: "☁️"
type: "tech"
topics: ["aws", "waf", "apigateway"]
published: false
---

# はじめに

2026/11/23 に発表された「AWS WAF announces automated discovery and protection for API endpoints」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/api-security-with-waf/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | 組織全体の API を API Portal で自動で見つけ、新しいマネージドルールグループ「API Security」で守れるようになった（一般提供） |
| **料金** | What's New に料金の記載なし（AWS WAF の料金ページを参照） |
| **対象** | API Portal は 32 リージョン。API Security は AWS WAF が使えるリージョン（GovCloud・中国・European Sovereign Cloud を除く） |

:::details そもそも 何が登場する？
| 名前 | ひとことで |
|---|---|
| AWS WAF | Web アプリや API の手前に置いて、怪しいリクエストを止める門番 |
| マネージドルールグループ | AWS などが用意した、すぐ使える防御ルールのセット |
| API Portal | 今回 API Gateway に追加された、組織内の API を一覧にする機能 |
| シャドー API / ゾンビ API | 管理する側が把握していない API / もう使われていないのに残っている API |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| API を見つける | 自分で棚卸しする必要があった | API Gateway・ALB・CloudFront の背後の API を、トラフィックログと設定の記録から自動で見つける。エージェントの導入やログ転送は不要 |
| 守る | 攻撃ごとにルールを自分で書く必要があった | API Security ルールグループで、BOLA[^bola]、認証の不備・クレデンシャルスタッフィング[^stuffing]、API の偵察・列挙に対応 |
| 状況の把握 | ― | WAF が検知したイベントも API Portal の検出結果にまとまる |

**どんなときにうれしい？**
「どこに API があるのか分からない」「WAF を付け忘れた API がないか不安」というときに、見つけるところから守るところまでを、ルールを自分で書かずに進められます。

:::message
**確認ポイント**
API Gateway コンソールの API Portal で検出された API と、WAF の保護がないという検出結果を見る。WAF の Web ACL に API Security ルールグループを追加する画面も確認する
キーワード: AWS WAF API Security, API Portal, BOLA, shadow API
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
- [AWS WAF announces automated discovery and protection for API endpoints](https://aws.amazon.com/about-aws/whats-new/2026/11/api-security-with-waf/)

[^bola]: リクエストの中の ID（例: `/users/123` の `123`）を書き換えるだけで、ほかの人のデータが見えてしまう不具合。API でもっとも狙われやすい弱点の 1 つ。
[^stuffing]: どこかで漏れた ID とパスワードの組み合わせを、別のサービスで大量に試す攻撃。
