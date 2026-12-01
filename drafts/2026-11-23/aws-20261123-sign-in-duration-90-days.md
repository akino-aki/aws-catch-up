---
title: "【2026/11/23 アップデート】aws login のサインインを最大 90 日保てるようになった"
emoji: "☁️"
type: "tech"
topics: ["aws", "iam", "cli"]
published: false
---

# はじめに

2026/11/23 に発表された「AWS Sign-In introduces configurable Sign-in duration of up to 90 days」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/configurable-aws-sign-in-duration/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | OAuth[^oauth] のサインインセッションを保つ期間を、IAM ユーザー・ロールごとに最大 90 日まで設定できるようになった |
| **料金** | What's New に料金の記載なし |
| **対象** | すべての商用リージョン。IAM コンソール・CLI・IAM API で設定できる |

:::details そもそも AWS Sign-In と aws login とは？
| 名前 | ひとことで |
|---|---|
| AWS Sign-In | AWS にサインインするための仕組み全体 |
| `aws login` | AWS CLI からブラウザ経由でサインインし、一時的な認証情報を受け取るコマンド |
| AWS MCP Server | AI エージェントが AWS を操作するための MCP サーバー |
| アクセスキー | 長期間有効な ID とシークレットの組。漏れると悪用され続ける危険がある |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| サインインの保たれる期間 | 決まった上限があり、こまめにサインインし直す必要があった | 管理者が IAM ユーザー・ロールごとに最大 90 日まで延ばせる |
| 対象 | ― | AWS CLI（`aws login`）、AWS MCP Server、そのほか OAuth に対応したアプリ |
| マネジメントコンソール | ― | 影響なし |
| 既定の動き | ― | 管理者が長く設定しない限り、これまでと同じ |

**どんなときにうれしい？**
長時間動く AI エージェントや、毎日 CLI を使う開発で、何度もサインインし直す手間を減らせます。そのうえで、長期間有効なアクセスキーの代わりに、更新される短期の認証情報を使い続けられます。

:::message alert
期間を長くすると、そのぶんセッションが乗っ取られたときの影響も長く続きます。必要なユーザー・ロールだけに絞って設定するのがよさそうです。
:::

:::message
**確認ポイント**
IAM コンソールのユーザー・ロールの設定で Sign-in duration の項目を見る。条件キーで制限する方法もユーザーガイドで確認する
キーワード: AWS Sign-In duration, aws login, OAuth session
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
- [AWS Sign-In introduces configurable Sign-in duration of up to 90 days](https://aws.amazon.com/about-aws/whats-new/2026/11/configurable-aws-sign-in-duration/)

[^oauth]: パスワードを渡さずに、「この範囲の操作だけしてよい」という許可（トークン）を受け取る仕組み。
