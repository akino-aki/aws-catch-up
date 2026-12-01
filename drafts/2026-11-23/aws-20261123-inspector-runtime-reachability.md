---
title: "【2026/11/23 アップデート】Inspector が、実際に使われうる脆弱性かどうかを示すようになった"
emoji: "☁️"
type: "tech"
topics: ["aws", "inspector", "security"]
published: false
---

# はじめに

2026/11/23 に発表された「Amazon Inspector expands runtime reachability analysis for ECR and EC2 findings」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/inspector-runtime-reachability/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | ECR のコンテナイメージと EC2 の検出結果に、その脆弱性が実際に使われうる場所にあるか（runtime reachability[^reach]）の分析が付くようになった |
| **料金** | 追加料金なし |
| **対象** | Inspector が使えるすべてのリージョン |

:::details そもそも Amazon Inspector とは？
| 名前 | ひとことで |
|---|---|
| Amazon Inspector | EC2 やコンテナイメージなどを自動でスキャンして、既知の脆弱性を見つけるサービス |
| Amazon ECR | コンテナイメージを置いておく倉庫 |
| Inspector VM Scanner | EC2 の中にエージェントを入れてスキャンする方式 |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| 報告される脆弱性 | 使われていないパッケージのものも含めて、すべて同じように並んでいた | 「使われうるかどうか」の分析が付き、優先順位を付けやすい |
| コンテナイメージの判定 | ― | Dockerfile の WORKDIR・ENTRYPOINT・CMD で決まるパスにパッケージがあるか |
| EC2 の判定 | ― | 直近のスキャンで、そのパッケージがプロセスとして動いていたか |
| 既存の検出結果 | ― | 新しい検出結果から付き、既存のものにも順次付いていく |

**どんなときにうれしい？**
脆弱性が何百件も出て、どれから直せばよいか分からないとき。実際に動いているものから手を付けられます。

:::message alert
EC2 でこの分析を使うには、Inspector VM Scanner によるエージェントベースのスキャンが必要です。
:::

:::message
**確認ポイント**
Inspector コンソールの検出結果（Findings）の詳細で、runtime reachability の項目を見る
キーワード: Amazon Inspector runtime reachability, Inspector VM Scanner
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
- [Amazon Inspector expands runtime reachability analysis for ECR and EC2 findings](https://aws.amazon.com/about-aws/whats-new/2026/11/inspector-runtime-reachability/)

[^reach]: 「到達できる」という意味。ここでは、脆弱なコードがアプリから実際に呼ばれうる場所にあるかどうか。
