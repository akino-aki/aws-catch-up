---
title: "【2026/11/29 アップデート】外部サービスのトークンや API キーを渡す IAM Credential Broker が登場"
emoji: "☁️"
type: "tech"
topics: ["aws", "iam", "oauth"]
published: false
---

# はじめに

2026/11/29 に発表された「AWS announces the public preview of AWS IAM Credential Broker」について、調べたことをまとめます。

https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/

:::message
- 🤖 **AIの解説** は Claude が書いた解説です。内容がまちがっている可能性があります
- ✍️ **自分の調査・勉強結果** は、自分で実際に確認・調査した内容です
:::

# 🤖 AIの解説

| 項目 | 内容 |
|---|---|
| **要約** | アプリや AI エージェントが、Snowflake・Salesforce・Azure・Google Cloud などにアクセスするための OAuth トークンや API キーを、1 つの API で受け取れるようになった（パブリックプレビュー） |
| **料金** | プレビュー期間中は追加料金なし |
| **対象** | すべての商用リージョン |

:::details そもそも 何が登場する？
| 名前 | ひとことで |
|---|---|
| OAuth のアクセストークン | パスワードを渡さずに「この範囲の操作をしてよい」と示すための、期限付きの許可証 |
| API キー | サービスを呼び出すための合言葉。長期間有効なことが多い |
| ID プロバイダー（IdP） | ユーザーの身元を確認する仕組み。Okta、Microsoft Entra ID、Auth0 など |
:::

**今回なにが変わった？**

| | これまで | これから |
|---|---|---|
| 外部サービスの認証 | アプリごとに OAuth の処理や秘密情報の管理を作る必要があった | 1 つの API で、使っている IdP を通じて認証情報を受け取れる |
| 対応する OAuth の流れ | ― | マシン同士（client credentials）、ユーザーから委任（authorization code）、ユーザーの代理（token exchange）の 3 つ |
| 秘密情報の置き場所 | コードや設定、環境変数 | Credential Broker が保管し、OAuth ではコードに渡るのは短期のトークンだけ |
| トークンの更新 | ― | ユーザーが一度承認すれば、裏で自動で更新される |
| 権限 | ― | エージェントがユーザーの代わりに動くときは、そのユーザーの権限だけを使う |

**どんなときにうれしい？**
AI エージェントに社外の SaaS を操作させたいけれど、長期間有効なシークレットをエージェントの設定に置きたくないとき。主要なサービス向けのテンプレートもあり、それ以外の OAuth のサービスも独自に設定して追加できます。

:::message alert
パブリックプレビューの段階なので、仕様が変わる可能性があります。
:::

:::message
**確認ポイント**
IAM コンソールの Credential Broker の画面で、プロバイダーのテンプレートの一覧と、IdP とのつなぎ方を見る
キーワード: AWS IAM Credential Broker, OAuth token exchange, client credentials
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
- [AWS announces the public preview of AWS IAM Credential Broker](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/)
