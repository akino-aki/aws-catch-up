---
title: "【2026/12/8 アップデート】制限された AWS アカウントの確認と復旧を、1 つの画面で進められるように"
emoji: "☁️"
type: "tech"
topics: ["aws", "support"]
published: false
---

# はじめに

2026/12/8 に発表された「Account Resolution Center is now available in AWS Support」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/12/account-resolution-center/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | アクセスが制限された AWS アカウントの本人確認や復旧を、AWS Support Center の中で手順に沿って自分で進められる Account Resolution Center が登場した |
| **料金** | 追加料金なし |
| **対象** | バージニア北部リージョン。マネジメントコンソールの 13 言語すべてに対応 |

:::details そもそも「アカウントの制限」とは？
| 名前 | ひとことで |
|---|---|
| アカウントの制限 | 不正利用の疑いや、本人確認ができていないなどの理由で、AWS がアカウントの操作を止めている状態 |
| ルートユーザー | アカウントを作ったときのメールアドレスでサインインする、いちばん強い権限を持つユーザー |
| AWS Support Center | AWS への問い合わせや、サポートに関する手続きをする画面 |

家の鍵を盗まれたかもしれないときに、管理会社で「本人確認 → 鍵の交換 → 不審な物がないか確認」を窓口 1 つで済ませられるようになった、というイメージです。
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| 手続きの場所 | ツールや連絡手段がばらばらで、複数のチームに問い合わせることも多かった | Support Center の 1 つの画面にまとまった |
| 進み具合 | どこまで進んだか分かりにくかった | 進捗を確認しながら進められる |
| できること | − | 本人・事業の情報や書類の提出、アクセスの安全化、身に覚えのないリソースの確認と削除、復旧リクエストの送信 |

**どんなときにうれしい？**
アカウントが乗っ取られて知らない EC2 インスタンスが立っていた、といったときに、何をすればよいか迷わずに復旧まで進めたいとき。

:::message alert
使うには、ルートユーザーとして Support Center にサインインする必要があります。ルートユーザーのメールアドレスやパスワード・MFA を日ごろから確実に管理しておくことが前提になります。
:::

:::message
**確認ポイント**
ルートユーザーで AWS Support Center を開き、Account Resolution Center の入口を探す
キーワード: Account Resolution Center, account recovery, AWS Support User Guide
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
- [Account Resolution Center is now available in AWS Support](https://aws.amazon.com/about-aws/whats-new/2026/12/account-resolution-center/)
