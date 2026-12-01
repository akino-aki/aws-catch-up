---
title: "【2026/11/25 アップデート】新しい音声認識モデル Amazon Transcribe Turbo のプレビューが始まった"
emoji: "☁️"
type: "tech"
topics: ["aws", "transcribe"]
published: false
---

# はじめに

2026/11/25 に発表された「Amazon Transcribe Turbo: more accurate transcripts and natural turn-taking for voice agents, now in public preview」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/transcribe-turbo-preview/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | 次世代の音声認識モデル Transcribe Turbo が、バッチとストリーミングでパブリックプレビューになった。音声エージェント向けの機能も追加 |
| **料金** | 音声エージェント向けの 2 つの機能は追加料金なし |
| **対象** | プレビューは米国東部（オハイオ）。日本語はバッチでプレビュー |

:::details そもそも Amazon Transcribe とは？
| 名前 | ひとことで |
|---|---|
| Amazon Transcribe | 音声を文字に書き起こすサービス |
| バッチ / ストリーミング | 録音済みのファイルをまとめて書き起こす / 話しているそばから書き起こす |
| 音声エージェント | 電話などで人と声で会話する AI |
| カスタム語彙 | 製品名などの特殊な言葉を正しく認識させるための単語リスト |
:::

**今回なにが変わった？**

| 項目 | 内容 |
|---|---|
| 精度 | ストリーミングでは今のモデルより WER[^wer] が英語で約 14%、ほかの言語で 11% 下がる（相対）。数字・日付・金額・電話番号・住所の書式の正確さも 20 ポイント以上向上 |
| ストリーミングの言語 | 英語、ポルトガル語、フランス語、イタリア語、ドイツ語、スペイン語 |
| バッチの言語 | 英語は多くのリージョンで一般提供。日本語・中国語・韓国語などはプレビュー（WER 約 16% 減） |
| セマンティックターンテイキング | 無音だけでなく、話した内容と話し方[^prosody]から「話し終わった」を判断する。約 615 ms で反応し、割り込み率は 5% |
| 実行時の ASR ヒント | 会話の各ターンの前に、メニューの選択肢や期待する名前・種類（日付・電話番号など）を渡せる。英語のデータでメニューの振り分け精度が 87% → 97% |

**どんなときにうれしい？**
電話の自動応答で、「250 ドルを…普通預金に」のように間を空けて話す人の途中で AI が割り込んでしまったり、「はい」の一言なのに無音のタイムアウトまで待たされたりするのを減らせます。

:::message alert
プレビューは米国東部（オハイオ）だけです。音声エージェント向けの 2 つの機能は、リリース時点では英語のみで、ほかの言語は 2026 年 12 月末までに対応予定です。
:::

:::message
**確認ポイント**
ストリーミングで EndOfTurnDetection を有効にし、ConfigureEvent でヒントを送る方法を、Builder Center のブログと GitHub のサンプルで見る
キーワード: Amazon Transcribe Turbo, semantic turn-taking, EndOfTurnDetection, ConfigureEvent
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
- [Amazon Transcribe Turbo: more accurate transcripts and natural turn-taking for voice agents, now in public preview](https://aws.amazon.com/about-aws/whats-new/2026/11/transcribe-turbo-preview/)

[^wer]: Word Error Rate（単語誤り率）。書き起こしで間違えた単語の割合で、小さいほど正確。
[^prosody]: 声の高さや速さ、間の取り方など、言葉の中身以外の話し方の特徴。
