---
title: "【2026/12/7 アップデート】Bedrock の Claude Sonnet 5.5 を、日本国内だけで推論させて使えるように"
emoji: "☁️"
type: "tech"
topics: ["aws", "bedrock", "claude"]
published: false
---

# はじめに

2026/12/7 に発表された「Claude Sonnet 5.5 on Amazon Bedrock cross-Region inference is now available in Japan」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/12/claude-sonnet-5-5-japan-cris/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | Claude Sonnet 5.5 を、東京と大阪の間だけでリクエストを振り分ける「日本のクロスリージョン推論」で呼び出せるようになった |
| **料金** | What's New には記載なし。Bedrock の料金ページで確認する（地域の制約がないグローバル版のほうが少し安いとされる） |
| **対象** | 東京リージョン・大阪リージョン |

:::details そもそも Amazon Bedrock のクロスリージョン推論とは？
| 名前 | ひとことで |
|---|---|
| Amazon Bedrock | Claude など、いろいろな会社の生成 AI モデルを API で呼び出せるサービス |
| クロスリージョン推論 | 1 つのリージョンが混んでいるとき、決められた範囲の別のリージョンにリクエストを回して処理してくれる仕組み[^cris] |
| 推論プロファイル | 「どの範囲のリージョンに回してよいか」を決めた設定。モデル ID の代わりにこの ID を指定して呼び出す |

レジ待ちの列が長いとき、同じ系列の近くのお店に案内してもらえるようなもの。「日本の」プロファイルなら、案内先は日本国内のお店（東京・大阪）だけになります。
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| Claude Sonnet 5.5 の処理場所 | 日本国内に限定する選択肢はなかった | 日本のプロファイルを使えば、東京と大阪の間だけで処理され、データは国内にとどまる |
| 呼び出し方 | − | 東京か大阪から、推論プロファイル ID `jp.anthropic.claude-sonnet-5-5` を指定する |

**どんなときにうれしい？**
「データを国外に出さない」決まりがあって最新の Claude を使えなかった人が、コーディング支援やエージェントの用途で試せるようになる。場所の制約がなければ、グローバルのプロファイルを使ってより多くの処理量を確保することもできる。

:::message
**確認ポイント**
Bedrock コンソールの推論プロファイル（Cross-region inference）の一覧で、`jp.` で始まるプロファイルを探す
キーワード: Japan cross-Region inference, geographic inference profile, jp.anthropic.claude-sonnet-5-5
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
- [Claude Sonnet 5.5 on Amazon Bedrock cross-Region inference is now available in Japan](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-sonnet-5-5-japan-cris/)

[^cris]: 呼び出した側のリージョン（ソースリージョン）から見て、プロファイルで決められた範囲のリージョンのどこかで処理される。
