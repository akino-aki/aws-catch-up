---
title: "【2026/12/9 アップデート】AWS Transform が、変換した .NET アプリの動きを元と比べて確かめるように"
emoji: "☁️"
type: "tech"
topics: ["aws", "transform", "dotnet"]
published: false
---

# はじめに

2026/12/9 に発表された「AWS Transform now validates modernized .NET applications (Preview)」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/12/atx-dotnet-validation/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | AWS Transform で古い .NET アプリを新しくしたあと、元のアプリと同じように動くかを自動で比べ、違いがあればコードを直してくれる検証機能がプレビューで登場した |
| **料金** | 追加料金なし |
| **対象** | バージニア北部・カナダ中部・ムンバイ・ソウル・シドニー・東京・フランクフルト・ロンドンの 8 リージョン（プレビュー） |

:::details そもそも AWS Transform とは？
| 名前 | ひとことで |
|---|---|
| AWS Transform | 古いアプリやシステムを、AI エージェントの力で新しい形に作り変える（モダナイズする）サービス |
| .NET Framework → .NET | Windows 専用だった古い .NET から、Linux でも動く新しい .NET に移すのが代表的なモダナイズ |
| Visual Studio | Microsoft の開発ツール。ここで検証が実行される |
:::

**今回なにが変わった？**

| 検証の種類 | 内容 |
|---|---|
| コードの完全性 | 元のコードのすべてに、変換後の対応するコードがあるか（抜けや空の仮実装がないか）を確かめる |
| UI 検証（Web の画面） | 各ページを開いて変換前後のスクリーンショットを撮り、見た目やレイアウトの違いを直す |
| 機能検証（Web API） | 各エンドポイントを呼び出し、変換前後のレスポンスを比べて違いを直す |
| 記録 | 結果はスクリーンショットやレスポンスを並べた形で変換レポートに残り、検証した証拠として使える |

**どんなときにうれしい？**
AI に大量のコードを書き換えてもらったあと、「本当に前と同じに動くの？」を人が全部確かめるのは大変。その確認の手間を減らし、結果を残しておきたいとき。

:::message alert
プレビューのため、正式版までに変わる可能性があります。UI 検証と機能検証は、ジョブ開始時に「Run and validate applications」を選んだときだけ、Visual Studio 上で行われます（Web の画面から始めたジョブも Visual Studio で実行）。
:::

:::message
**確認ポイント**
AWS Transform で .NET のジョブを始めるときのオプションと、終わったあとの変換レポートの検証結果を見る
キーワード: AWS Transform .NET validation, Run and validate applications, code completeness validation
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
- [AWS Transform now validates modernized .NET applications (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/atx-dotnet-validation/)
