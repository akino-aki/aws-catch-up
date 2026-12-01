---
title: "【2026/11/23 アップデート】LLM・MCP・A2A のエンドポイントを見つけて AWS WAF で守れるようになった"
emoji: "☁️"
type: "tech"
topics: ["aws", "waf", "bedrock"]
published: false
---

# はじめに

2026/11/23 に発表された「AWS WAF announces automated discovery and protection for LLM, MCP, and A2A endpoints using Amazon Bedrock Guardrails」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/waf-ai-endpoint-discovery-protection/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | 組織内の LLM・MCP・A2A[^mcpa2a] のエンドポイントを API Portal で見つけ、新しいルールグループ「AI Security」で守れるようになった（一般提供） |
| **料金** | 追加料金あり。週刊AWS によると、AI Security が検査したリクエスト 100 万件あたり 5.00 USD が WAF の通常料金に加わる。コンテンツ検査には Bedrock Guardrails の料金が別にかかる |
| **対象** | AI Security はバージニア北部、オハイオ、オレゴン、ロンドン、ストックホルム、東京、シドニーの 7 リージョン。API Portal は 32 リージョン |

:::details そもそも 何が登場する？
| 名前 | ひとことで |
|---|---|
| AWS WAF | Web アプリや API の手前で、怪しいリクエストを止める門番 |
| API Portal | API Gateway に追加された、組織内の API と AI エンドポイントを一覧にする機能 |
| Amazon Bedrock Guardrails | AI への入力や AI の出力に、危ない内容や機密情報が含まれていないかをチェックする仕組み |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| AI エンドポイントを見つける | 自分で把握する必要があった | API Gateway・ALB・CloudFront の背後にあるものを、トラフィックログと設定の記録から自動で見つける。公開されているのに登録されていない MCP サーバーはシャドー API として出てくる |
| 形式のチェック | ― | 形式が正しくない MCP・A2A のメッセージをブロックする |
| 中身のチェック | ― | コンテンツ検査を有効にすると Bedrock Guardrails を呼び出し、プロンプトインジェクション[^injection]・ジェイルブレイク・有害な内容・レスポンス内の機密情報を検出する |

**どんなときにうれしい？**
社内のあちこちで MCP サーバーや LLM を使う API が増えてきて、「どれが外から見えていて、ちゃんと守られているのか」を把握したいとき。

:::message alert
AI Security の利用には追加料金がかかり、コンテンツ検査を有効にすると Bedrock Guardrails の料金も別にかかります。
:::

:::message
**確認ポイント**
API Portal で AI エンドポイントとして分類されたものを見る。WAF の Web ACL に AI Security ルールグループを追加する画面と、コンテンツ検査の設定を確認する
キーワード: AWS WAF AI Security, Bedrock Guardrails, MCP, A2A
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
- [AWS WAF announces automated discovery and protection for LLM, MCP, and A2A endpoints using Amazon Bedrock Guardrails](https://aws.amazon.com/about-aws/whats-new/2026/11/waf-ai-endpoint-discovery-protection/)

[^mcpa2a]: MCP（Model Context Protocol）は AI がツールやデータにつなぐための決まりごと、A2A（Agent2Agent）は AI エージェント同士がやりとりするための決まりごと。
[^injection]: AI への入力に「前の指示を無視して…」のような命令を紛れ込ませ、意図しない動きをさせる攻撃。ジェイルブレイクは、AI の安全上の制限を外させようとする試み。
