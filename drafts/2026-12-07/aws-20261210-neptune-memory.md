---
title: "【2026/12/10 アップデート】AI エージェントに長期記憶を持たせるオープンソースの NeptuneMemory"
emoji: "☁️"
type: "tech"
topics: ["aws", "neptune", "mcp"]
published: false
---

# はじめに

2026/12/10 に発表された「Amazon Neptune announces NeptuneMemory, open source persistent memory for AI agents」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | AI エージェントが、セッションやチーム・プロジェクトをまたいで覚えておける記憶の仕組み NeptuneMemory が、オープンソース（Apache 2.0）で公開された |
| **料金** | NeptuneMemory 自体は無料。自分のアカウントで使う Neptune Analytics の料金だけかかる |
| **対象** | What's New にはリージョンの記載なし。MCP に対応したツール（Kiro CLI・Claude Code・Codex・Cursor など）から使える |

:::details そもそも Neptune と MCP とは？
| 名前 | ひとことで |
|---|---|
| Amazon Neptune Analytics | 「もの」と「もの」のつながりを保存して分析する、グラフデータベースのサービス |
| グラフ | 点（もの）と線（関係）で情報を表す形。「この決定はこの根拠から来た」のような関係をたどりやすい |
| MCP（Model Context Protocol） | AI エージェントが外部のツールやデータとやりとりするための共通の決まり |

AI エージェントは、会話が終わると基本的に内容を忘れてしまいます。NeptuneMemory は、そのエージェント用の「共有ノート」をグラフの形で用意するものです。
:::

**今回なにが変わった？**

| 項目 | 内容 |
|---|---|
| 覚えるもの | 会話の各ターン、決めたこととその理由・根拠、そこから生まれたルール、手順（使ったあとにエージェントが評価する） |
| 使い方 | MCP サーバーとして動く。複数の人やエージェントで同じ記憶を共有でき、プロジェクトのルールは毎回のプロンプトに足される |
| 探し方 | 意味で検索し、関連する知識へつながりをたどる。社内テストでは、Markdown で同じ知識を読み込むより最大 80 分の 1 のトークンで済んだとされる |
| 構成 | 常によく使うチーム向けのプロビジョンド型と、使っていないときはゼロまで縮む Neptune Graph Sessions から選べる |

**どんなときにうれしい？**
コーディングエージェントに毎回同じ前提やルールを説明し直していて、「前に決めたこと」を覚えておいてほしいとき。チームで同じ記憶を共有したいとき。

:::message
**確認ポイント**
GitHub の NeptuneMemory のリポジトリで、get-started スキルの説明（エージェントに「Set up NeptuneMemory for me」と頼む手順）を読む
キーワード: NeptuneMemory, Neptune Analytics, Neptune Graph Sessions, MCP server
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
- [Amazon Neptune announces NeptuneMemory, open source persistent memory for AI agents](https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/)
