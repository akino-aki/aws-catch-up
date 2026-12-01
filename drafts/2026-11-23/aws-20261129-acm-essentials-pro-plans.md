---
title: "【2026/11/29 アップデート】ACM に組織全体の証明書をまとめて管理できる Essentials・Pro プランが登場"
emoji: "☁️"
type: "tech"
topics: ["aws", "acm", "certificate"]
published: false
---

# はじめに

2026/11/29 に発表された「AWS Certificate Manager announces Essentials and Pro plans」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-certificate-manager-essentials-pro-plans/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | 組織内の全アカウント・全リージョンの証明書を 1 つの一覧で見て、メンバーアカウントにサインインせずに操作できる ACM プラン（Essentials・Pro）が一般提供になった。ACM のパブリック証明書は、エクスポートするものも含めて追加料金なしに |
| **料金** | 最低料金・前払いなし（プランの料金は ACM の料金ページ） |
| **対象** | ACM が使えるすべての商用リージョン。エンドポイントのテレメトリは東京を含む 14 リージョン |

:::details そもそも ACM とは？
| 名前 | ひとことで |
|---|---|
| AWS Certificate Manager（ACM） | HTTPS などに使う SSL/TLS 証明書を発行・管理するサービス |
| パブリック証明書 / プライベート証明書 | インターネットに公開するサイト用 / 社内など閉じた環境用 |
| AWS Private CA | 自分専用の認証局（プライベート証明書を発行する元）を作れるサービス |
| AWS Organizations | 複数の AWS アカウントをまとめて管理する仕組み |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| 証明書を探す・操作する | アカウントとリージョンごとにサインインするか、自分でスクリプトを作る | 管理アカウントから、パブリック・プライベート・インポートした証明書を 1 つの一覧で見て、更新や失効などをまとめて操作 |
| 使われている場所 | ― | AWS Workload Credentials Provider 4.0.1 以降のテレメトリで、どこで使われているかが分かる |
| Pro プラン | ― | Private CA から直接発行した証明書と、Private CA の認証局そのものも対象 |
| パブリック証明書の料金 | エクスポートできるものは有料だった | 追加料金なし |

**どんなときにうれしい？**
アカウントがたくさんあって、「期限切れが近い証明書はどこ？」「この証明書はどのサーバーで使っている？」を毎回探し回っているとき。

:::message alert
ACM プランを使うには AWS Organizations が必要です。
:::

:::message
**確認ポイント**
組織の管理アカウントで ACM コンソールを開き、プランを選ぶ画面と証明書のインベントリを見る
キーワード: ACM plans Essentials Pro, AWS Workload Credentials Provider, AWS Private CA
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
- [AWS Certificate Manager announces Essentials and Pro plans](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-certificate-manager-essentials-pro-plans/)
