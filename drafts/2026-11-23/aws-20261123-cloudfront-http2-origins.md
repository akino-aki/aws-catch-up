---
title: "【2026/11/23 アップデート】CloudFront からオリジンへの接続に HTTP/2 を使えるようになった"
emoji: "☁️"
type: "tech"
topics: ["aws", "cloudfront"]
published: false
---

# はじめに

2026/11/23 に発表された「Amazon CloudFront Announces HTTP/2 Support for Connections to Origins」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/01/amazon-cloudfront-http2-origins/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | CloudFront がカスタムオリジン・VPC オリジンへ HTTP/2 でつなげるようになり、少ない接続で多くのリクエストを送れるようになった |
| **料金** | 追加料金なし |
| **対象** | すべての CloudFront エッジロケーション |

:::details そもそも CloudFront とオリジンとは？
| 名前 | ひとことで |
|---|---|
| Amazon CloudFront | 世界中の拠点（エッジ）から、コンテンツを利用者の近くで配る CDN |
| オリジン | CloudFront が中身を取りに行く元のサーバー。カスタムオリジンは EC2 や外部のサーバーなど、VPC オリジンは VPC 内のプライベートなサーバー |
| HTTP/1.1 と HTTP/2 | 1 本の接続で 1 つずつやりとりする方式と、1 本の接続で同時にたくさんやりとりできる方式 |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| オリジンへの接続 | HTTP/1.1 だけ。1 接続で 1 リクエストずつ | HTTP/2 も選べる。1 接続で多数のリクエストを送れる |
| アクセスが急に増えたとき | 接続を増やすしかなく、そのたびに TLS ハンドシェイク[^tls]の遅延と負荷が増えた | 同じ接続を使い回すので、オリジンの負担が減り応答が速くなる |
| オリジンが HTTP/2 非対応のとき | ― | 自動で HTTP/1.1 にフォールバックする |
| WebSocket | ― | extended CONNECT[^extconnect] に対応したものは HTTP/2 で使える |

**どんなときにうれしい？**
AI エージェントが MCP サーバーのツールを一度にたくさん呼ぶときや、モバイルアプリが API をたくさん呼ぶときのように、短いリクエストが一気に来るワークロードで効きます。

:::message
**確認ポイント**
CloudFront コンソールのオリジンの設定で、オリジンへの HTTP バージョンを選ぶ項目を見る
キーワード: CloudFront origin HTTP version, HTTP/2 to origin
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
- [Amazon CloudFront Announces HTTP/2 Support for Connections to Origins](https://aws.amazon.com/about-aws/whats-new/2026/01/amazon-cloudfront-http2-origins/)

[^tls]: 通信を暗号化するために、最初に鍵や証明書をやりとりする手続き。接続のたびに行うので、接続が多いと時間と負荷がかかる。
[^extconnect]: HTTP/2 の 1 本の接続の上で WebSocket を使うための仕組み（RFC 8441）。
