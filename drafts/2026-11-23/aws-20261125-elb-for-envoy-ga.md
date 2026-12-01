---
title: "【2026/11/25 アップデート】Envoy を AWS が運用してくれるロードバランサー ELB for Envoy が一般提供"
emoji: "☁️"
type: "tech"
topics: ["aws", "elb", "envoy"]
published: false
---

# はじめに

2026/11/25 に発表された「Elastic Load Balancing for Envoy is now generally available」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/elastic-load-balancing-for-envoy-generally-available/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | オープンソースの Envoy[^envoy] プロキシを動かす新しい種類のロードバランサー ELB for Envoy が一般提供になった |
| **料金** | ELB の料金ページを参照（What's New に金額の記載なし） |
| **対象** | 東京を含む 14 リージョン |

:::details そもそも ロードバランサーと Envoy とは？
| 名前 | ひとことで |
|---|---|
| Elastic Load Balancing（ELB） | 届いたリクエストを複数のサーバーに振り分けるサービス。ALB・NLB などの種類がある |
| Envoy | 細かいルーティングや認証などを足せる、高機能なプロキシ |
| Envoy Gateway | Kubernetes の Gateway API で Envoy を動かすためのプロジェクト |
| AWS Nitro System | EC2 を支えるハードウェアの仕組み。インスタンス同士をハードウェアのレベルで分ける |
:::

**今回なにが変わった？**

| | これまで（Envoy を自分で運用） | これから（ELB for Envoy） |
|---|---|---|
| アップグレード・パッチ | 自分で行う | CVE[^cve] を監視し、Envoy と OS のパッチを AWS が自動で当てる |
| キャパシティ | AZ をまたいで自分で管理 | AWS が管理する |
| 分離 | ― | ロードバランサーごとに専用の EC2 インスタンスで動き、Nitro で分離。Envoy のゼロデイもそのロードバランサーの中にとどまる |
| 既存の資産 | ― | Envoy の設定・拡張機能・コントロールプレーンをそのまま持ち込める。WebAssembly・Lua・外部処理で独自のロジックも足せる |
| AWS との連携 | ― | ACM、AWS WAF、VPC のセキュリティグループ、VPC の暗号化 |

**どんなときにうれしい？**
独自の認証やリクエストの書き換え、凝ったルーティングのために Envoy を使いたいけれど、Envoy のサーバーのお守りはしたくないとき。Kubernetes の Envoy Gateway を使っているなら、Gateway API のリソースを書き換えずに移せます。

:::message
**確認ポイント**
EC2 コンソールのロードバランサーの作成画面で、ELB for Envoy を選べるかを見る。ELB の料金ページで料金も確認する
キーワード: ELB for Envoy, Envoy Gateway remote infrastructure provider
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
- [Elastic Load Balancing for Envoy is now generally available](https://aws.amazon.com/about-aws/whats-new/2026/11/elastic-load-balancing-for-envoy-generally-available/)

[^envoy]: Lyft が開発したオープンソースのプロキシ。拡張しやすく、Kubernetes やサービスメッシュでよく使われる。
[^cve]: 公開されている脆弱性に付く通し番号（Common Vulnerabilities and Exposures）。
