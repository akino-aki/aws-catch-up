---
title: "【2026/11/23 アップデート】AWS WAF の料金が、守る対象とリクエスト量で決まる形に変わる"
emoji: "☁️"
type: "tech"
topics: ["aws", "waf"]
published: false
---

# はじめに

2026/11/23 に発表された「AWS WAF introduces simplified pricing」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-waf-introduces-simplified-pricing/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | WAF の料金が「どう設定したか」ではなく「何を守るか」で決まる、シンプルな形に変わる |
| **料金** | 2027/2/1 から新料金。リソース料金・基本リクエスト料金・高度な保護のプレミアムリクエスト料金の 3 つ |
| **対象** | 東京・大阪を含むすべての商用リージョンと GovCloud・中国・Isolated リージョン |

:::details そもそも AWS WAF の料金の仕組みとは？
| 名前 | ひとことで |
|---|---|
| AWS WAF | Web アプリや API の手前で、怪しいリクエストを止める門番 |
| Web ACL | 「どのルールでどう判断するか」をまとめた設定のかたまり。CloudFront や ALB などに付ける |
| ルール / ルールグループ | 「この条件なら止める」という判定の 1 つ 1 つ / それをまとめたもの |
| WCU[^wcu] | ルールの重さを表す単位 |
:::

**今回なにが変わった？**

| | これまで | これから（2027/2/1〜） |
|---|---|---|
| 料金の決まり方 | Web ACL・ルール・ルールグループの購読・キャパシティの段階ごとに別々の料金 | 守るリソース・検査するリクエスト・保護のレベルの 3 つ |
| Web ACL に含まれる WCU | 1,500 WCU | 2,500 WCU まで追加料金なし |
| Bot Control の一般的な保護・Anti-DDoS ルールグループ | 追加料金がかかった | 追加料金なしで追加できる |
| 高い料金がかかるもの | ― | Bot Control の対象を絞った保護、Fraud Control、API Security、AI Security で評価されたトラフィックにだけプレミアムリクエスト料金 |

**どんなときにうれしい？**
ルールを足したり変えたりするたびに料金を計算し直す必要がなくなり、使う前に費用の見通しを立てやすくなります。

:::message alert
新しい料金は 2027 年 2 月 1 日から適用されます。使い方によっては安くなるとは限らないので、料金ページで自分の構成の金額を確かめるのがよさそうです。
:::

:::message
**確認ポイント**
AWS WAF の料金ページで、新旧の料金の違いを確かめる
キーワード: AWS WAF simplified pricing, resource fee, premium request fee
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
- [AWS WAF introduces simplified pricing](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-waf-introduces-simplified-pricing/)

[^wcu]: WAF Capacity Unit。ルールの重さを表す単位で、Web ACL に入れられるルールの量の上限を決めている。
