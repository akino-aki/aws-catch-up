---
title: "【2026/11/23 アップデート】SageMaker AI で、予約したキャパシティを自分で一覧できるようになった"
emoji: "☁️"
type: "tech"
topics: ["aws", "sagemaker"]
published: false
---

# はじめに

2026/11/23 に発表された「Amazon SageMaker AI now supports viewing capacity reservations」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-capacity-reservations/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | SageMaker のキャパシティ予約[^capres]を、コンソール・CLI・SDK から自分で確認できるようになった |
| **料金** | 確認する機能そのものの料金は What's New に記載なし |
| **対象** | SageMaker HyperPod が使えるすべてのリージョン |

:::details そもそも SageMaker のキャパシティ予約とは？
| 名前 | ひとことで |
|---|---|
| Amazon SageMaker AI | 機械学習のモデルを作る・学習させる・動かすためのサービス |
| SageMaker HyperPod | たくさんの GPU を束ねて大きなモデルを学習させるためのクラスター |
| 推論エンドポイント | 学習したモデルを API として呼び出せるようにしたもの |
| キャパシティ予約 | 決まった期間・台数のインスタンスを先に押さえておく仕組み。ホテルの部屋を予約しておくイメージ |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| 予約の確認方法 | 自分で見る手段がなく、AWS サポートに聞く必要があった | コンソールの Reserved Capacity から、CLI・SDK からも一覧できる |
| 見られる情報 | ― | ステータス、インスタンスタイプ、AZ、台数、開始・終了時刻 |
| 予約の詳細ページ | ― | 推論エンドポイントの設定に使う予約の ARN と、その予約を使える HyperPod クラスター・推論エンドポイントとのひも付き状況 |

**どんなときにうれしい？**
「予約はいつまで？」「あと何台使える？」をサポートに問い合わせずにすぐ確かめられるので、学習ジョブや推論の計画が立てやすくなります。

:::message
**確認ポイント**
SageMaker コンソールの Reserved Capacity の画面で、予約の一覧と詳細ページを見る
キーワード: SageMaker Capacity Reservations, ML reservation ARN, HyperPod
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
- [Amazon SageMaker AI now supports viewing capacity reservations](https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-capacity-reservations/)

[^capres]: 「この期間、このインスタンスをこれだけの台数使う」という枠を、あらかじめ押さえておくこと。GPU のように取り合いになりやすいインスタンスで、必要なときに確実に使うために利用する。
