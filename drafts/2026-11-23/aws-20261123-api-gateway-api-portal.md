---
title: "【2026/11/23 アップデート】API Gateway に、組織内の API を一覧にする API Portal が登場"
emoji: "☁️"
type: "tech"
topics: ["aws", "apigateway"]
published: false
---

# はじめに

2026/11/23 に発表された「Amazon API Gateway announces API Portal」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-api-gateway-announces-api-portal/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | API Gateway・ALB・CloudFront の背後にある API と AI エンドポイントを、組織全体で自動で見つけて、管理・ドキュメント化できる API Portal が登場した |
| **料金** | What's New では API Gateway の FAQ と料金ページを参照するよう案内されている |
| **対象** | 32 のリージョン |

:::details そもそも Amazon API Gateway とは？
| 名前 | ひとことで |
|---|---|
| Amazon API Gateway | API の入口を作って、認証やアクセス数の制限などをまとめて受け持つサービス |
| シャドー API | 動いているのに、管理する側が把握していない API |
| スロットリング | 一度に来るリクエストが多すぎるときに、受け付ける量を制限すること |
| ドキュメントポータル | API の使い方を説明する Web サイト。社内や取引先の開発者向けに公開する |
:::

**今回なにが変わった？**

| 項目 | 内容 |
|---|---|
| API の見つけ方 | AWS 側のトラフィックログと設定の記録から、常に最新の一覧を作る。インストール・ログ転送・経路の変更は不要。1 アカウントでも組織全体でも使える |
| 分類 | 見つけた API はまずシャドー API として扱い、管理対象にするか選ぶ。公開・非公開の区別や、MCP サーバー・A2A サーバー・LLM エンドポイントの識別もする |
| 管理対象の API | トラフィックが止まったもの・所有者がいなくなったものを知らせ、認証・スロットリング・WAF の保護があるかを評価する |
| ドキュメント | 管理対象の API を、独自のデザイン・Cognito による認証・Try it ページ付きのドキュメントポータルで公開できる。既存の API Gateway Portals もここから管理する |

**どんなときにうれしい？**
「いつの間にか増えた API がどこにあって、誰が持ち主で、ちゃんと守られているのか」を、仕組みを入れずに見える化したいとき。

:::message
**確認ポイント**
API Gateway コンソールの API Portal で、見つかった API の一覧と、セキュリティの評価結果を見る
キーワード: Amazon API Gateway API Portal, shadow API, Documentation Portals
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
- [Amazon API Gateway announces API Portal](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-api-gateway-announces-api-portal/)
