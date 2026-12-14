---
title: "【2026/12/10 アップデート】Amazon SES で、届いたメールに AI エージェントが自動で返信できるように"
emoji: "☁️"
type: "tech"
topics: ["aws", "ses", "agentcore"]
published: false
---

# はじめに

2026/12/10 に発表された「Amazon SES introduces Autonomous Replies to enable AI-powered email conversations」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-autonomous-replies/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | SES で送ったメールへの返信や、問い合わせ用アドレスに届いたメールを AI エージェントに渡し、同じスレッドで自動返信できる Autonomous Replies が登場した |
| **料金** | 金額の記載はなし。メール送信や AgentCore・Lambda など、使う仕組みの通常料金がかかる（SES の料金ページを参照） |
| **対象** | SES が使えるすべてのリージョン。コンソールのセットアップウィザードは、Essentials / Pro / Enterprise プランで、かつ AgentCore が使えるリージョンのみ |

:::details そもそも Amazon SES とは？
| 名前 | ひとことで |
|---|---|
| Amazon SES | アプリからメールを送ったり、届いたメールを受け取ったりできるメール配信サービス |
| Amazon Bedrock AgentCore | AI エージェントを動かすための土台となるサービス |
| AWS Lambda | サーバーを用意せずにプログラムを動かせるサービス。自前の処理を書くときに使う |
| スレッド | 1 つの話題についての、メールのやりとりのまとまり |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| 送ったメールへの返信 | 受け取る仕組みや返信処理を自分で作る必要があった | AI エージェント（または Lambda）が読んで、同じスレッドで返信できる |
| 問い合わせアドレス | − | サポート用・予約用などのアドレスに届いた新しいメールにも、エージェントが対応できる |
| SES が受け持つこと | 送信が中心 | 受信・スレッドの管理・会話の履歴・返信の配信まで受け持つ。開発者は返事の中身に集中できる |

**どんなときにうれしい？**
注文確認や予約リマインダーのメールに「時間を変更したい」と返信が来たとき、その場で AI が受け付けて答えられるようにしたいとき。

:::message alert
料金プランが従量課金（à la carte）の場合、コンソールのウィザードは使えず、API での設定になります。
:::

:::message
**確認ポイント**
SES コンソールの「Autonomous replies」で、セットアップウィザードの流れを見る
キーワード: Amazon SES Autonomous Replies, Bedrock AgentCore, SES pricing plans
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
- [Amazon SES introduces Autonomous Replies to enable AI-powered email conversations](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-autonomous-replies/)
