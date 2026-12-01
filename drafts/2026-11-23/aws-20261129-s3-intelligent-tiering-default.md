---
title: "【2026/11/29 アップデート】S3 バケットの既定のストレージクラスを Intelligent-Tiering にできるようになった"
emoji: "☁️"
type: "tech"
topics: ["aws", "s3"]
published: false
---

# はじめに

2026/11/29 に発表された「Amazon S3 now supports setting S3 Intelligent-Tiering as the default storage class」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-intelligent-tiering-default-storage-class/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | 汎用バケットで、ストレージクラスを指定せずにアップロードしたオブジェクトを S3 Intelligent-Tiering に保存するよう設定できるようになった |
| **料金** | S3 Intelligent-Tiering の通常の料金以外は追加料金なし |
| **対象** | すべてのリージョン |

:::details そもそも ストレージクラスと Intelligent-Tiering とは？
| 名前 | ひとことで |
|---|---|
| ストレージクラス | S3 の保存先の種類。よく使うデータ向けの高めのものから、めったに使わないデータ向けの安いものまである |
| S3 Standard | 何も指定しないときに使われていた、よく使うデータ向けのクラス |
| S3 Intelligent-Tiering | アクセスの頻度を見て、データを安い層へ自動で移してくれるクラス。取り出しの料金はかからない |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| 指定なしでアップロードしたとき | S3 Standard に保存 | バケットの設定次第で S3 Intelligent-Tiering に保存 |
| Intelligent-Tiering を使う方法 | アップロードするプログラムやツールごとに指定する、またはライフサイクルルールで移す | バケットの既定を変えるだけ。アップロード側は変えなくてよい |
| ストレージクラスを明示したリクエスト | ― | これまでどおり指定したクラスに保存 |

**どんなときにうれしい？**
いろいろなツールや外部サービスが同じバケットに書き込んでいて、それぞれの設定を直すのが大変なときに、バケット側の設定 1 つでストレージ料金を抑えられます。

:::message alert
S3 Intelligent-Tiering には、オブジェクト数に応じた監視・自動化の料金がかかります。小さなオブジェクトが大量にある場合は、料金ページで確かめるのがよさそうです。
:::

:::message
**確認ポイント**
S3 コンソールのバケットのプロパティで、デフォルトのストレージクラスを設定する項目を見る
キーワード: S3 default storage class, S3 Intelligent-Tiering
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
- [Amazon S3 now supports setting S3 Intelligent-Tiering as the default storage class](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-intelligent-tiering-default-storage-class/)
