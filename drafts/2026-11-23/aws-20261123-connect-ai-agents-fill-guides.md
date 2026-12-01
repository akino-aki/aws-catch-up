---
title: "【2026/11/23 アップデート】Amazon Connect の AI エージェントが、通話中に手順ガイドの入力を手伝う"
emoji: "☁️"
type: "tech"
topics: ["aws", "amazonconnect"]
published: false
---

# はじめに

2026/11/23 に発表された「Amazon Connect Customer AI agents now fill in step-by-step guides」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/connect-ai-agents-fill-guides/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | 顧客との会話の内容から、AI エージェントが step-by-step guides の入力欄を埋めたり、更新を提案したりするようになった |
| **料金** | What's New に料金の記載なし |
| **対象** | バージニア北部、オレゴン、ソウル、シンガポール、シドニー、東京、カナダ中部、フランクフルト、ロンドンの 9 リージョン |

:::details そもそも Amazon Connect の step-by-step guides とは？
| 名前 | ひとことで |
|---|---|
| Amazon Connect Customer | クラウドで動くコンタクトセンター（電話やチャットの窓口）のサービス |
| step-by-step guides | 「予約の変更」「保険金の請求」のような定番の対応ごとに、管理者が作っておく入力フォームや画面 |
| AI エージェント | Connect に組み込まれた、会話を理解して手伝ってくれる AI |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| ガイドの入力 | オペレーターが会話しながら手で入力していた | ガイドを開いたときに AI が入力し、会話中も更新を提案する |
| 人の役割 | すべて手入力 | 提案を 1 件ずつ、またはまとめて承認・却下し、必要なら直してから送信する |

**どんなときにうれしい？**
たとえば航空会社への予約変更の電話で、予約番号・日程・座席の希望を会話から拾って埋めてくれるので、オペレーターはメモを取るより相手の話を聞くことに集中できます。

:::message
**確認ポイント**
Amazon Connect の管理者ガイドの step-by-step guides のページで、AI エージェントによる入力の設定方法を見る
キーワード: Amazon Connect step-by-step guides, AI agents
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
- [Amazon Connect Customer AI agents now fill in step-by-step guides](https://aws.amazon.com/about-aws/whats-new/2026/11/connect-ai-agents-fill-guides/)
