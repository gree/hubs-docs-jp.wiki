---
id: hubs-cloud-aws-domain-recipes
title: ドメインレシピ
sidebar_label: ドメインレシピ
---
[オリジナル](https://hubs.mozilla.com/docs/hubs-cloud-aws-domain-recipes.html)

<!-- When creating your Hubs Cloud stack on AWS you will be asked to provide a number of domains: -->
AWSでHubs Cloudのスタックを作成する場合、以下のドメインを求められます。

- **サイトのドメイン名（Site Domain Name）**
- **内部ドメイン（Internal Domain）**
- **ショートリンクのためのドメイン（Short Link Domain）**
- **外部発信できるメールのためのドメイン（Outgoing Email Domain）**
- **外部発信するメールのサブドメイン (Outgoing Email Subdomain Prefix)**

<!-- This guide provides a few recipes for setting up your domains before creating your stack. -->
このガイドでは、スタックを作成する前にドメインを設定するためのいくつかのレシピを提供します。

<!-- To simplify setup, it's highly recommended you transfer any relevant domains to Route 53, since Hubs Cloud will then be able to manage DNS and SSL certificate renewals for you. -->
セットアップを簡略化するために、関連するドメインをRoute 53に転送することを強くお勧めします。Hubs Cloud が DNS と SSL 証明書の更新を管理できるようになるためです。

### レシピ1：Route 53での専用ドメイン

- トップレベルのドメイン `myhub.com`でサイトを実行します。
- `myhub.com` はRoute 53に登録されています。
- `myhub.link`で短いリンクを作成し、 `mail.myhub.com` からメールを送信します。
- `myhub.com`を他のサイトや用途で*利用していない。*

#### レシピ：

- Route 53で `myhub.link` を登録して設定します。
- スタックを作成するときは、以下を指定します。
  - **Site Domain Name**: `myhub.com`
  - **Site is Set Up On Route 53**: `Yes`
  - **Internal Domain**: `myhub.com`
  - **Short Link Domain**: `myhub.link`
  - **Outgoing Email Domain**: `myhub.com`
  - **Outgoing Email Subdomain Prefix**: `mail`

### レシピ2：Route 53での専用サブドメイン

- トップレベルのドメイン `hub.mysite.com` でサイトを実行します。
- `mysite.com` はRoute 53に登録されています。
- `myhub.link`の短いリンク、 `mail.mysite.com` からのメールが必要です。
- `mysite.com`を他のサイトや用途で*利用していない。*

#### レシピ：

- Route 53で `myhub.link` を登録して設定します。
- スタックを作成するときは、以下を指定します。
  - **Site Domain Name**: `hub.mysite.com`
  - **Site is Set Up On Route 53**: `Yes`
  - **Internal Domain**: `mysite.com`
  - **Short Link Domain**: `myhub.link`
  - **Outgoing Email Domain**: `mysite.com`
  - **Outgoing Email Subdomain Prefix**: `mail`

### レシピ3：Route 53での共用ドメイン

- トップレベルのドメイン `hub.mysite.com` でサイトを実行します。
- `mysite.com` はRoute 53に登録されています。
- `myhub.link`の短いリンク、 `mail.mysite.com` からのメールが必要です。
- `mysite.com`を他のサイトや用途で*利用していない。*

#### レシピ：

- Route 53で `myhub.link` を登録して設定します。
- ルート53で *internal domain* を登録して設定します。 これは任意の名前にすることができ、ユーザーには表示されません。 例： `mysite-internal.com`.
- スタックを作成するときは、以下を指定します。
  - **Site Domain Name**: `hub.mysite.com`
  - **Site is Set Up On Route 53**: `Yes`
  - **Internal Domain**: `mysite-internal.com`
  - **Short Link Domain**: `myhub.link`
  - **Outgoing Email Domain**: `mysite.com`
  - **Outgoing Email Subdomain Prefix**: `mail`

### レシピ4：Route 53ではないドメイン

- トップレベルのドメイン `mysite.com`でサイトを実行します。
- `mysite.com`は、Route 53に登録されて *いません。*
- `myhub.link` に短いリンクが必要です

#### レシピ：

- Route 53で `myhub.link` を登録して設定します。
- ルート53で *internal domain* を登録して設定します。 これは任意の名前にすることができ、ユーザーには表示されません。 例： `mysite-internal.com`.
- Route 53で *internal domain* を登録して設定します。 これは送信メールに使用されます。 既存のメールプロバイダーがある場合は、カスタムメールドメインは必要なく、内部ドメインを指定できます。 例えば `mysite-mail.com`.
- スタックを作成するときは、以下を指定します。
  - **Site Domain Name**: `mysite.com`
  - **Site is Set Up On Route 53**: `No`
  - **Internal Domain**: `mysite-internal.com`
  - **Short Link Domain**: `myhub.link`
  - **Outgoing Email Domain**: `mysite-mail.com`
  - **Outgoing Email Subdomain Prefix**: `mail`
- [既存のドメインを使用する](./hubs-cloud-aws-existing-domain.md) の SSL 証明書のステップに従ってください。

### レシピ5：Route 53管理下ではないサブドメイン

- トップレベルのドメイン `hub.mysite.com` でサイトを実行します。
- `mysite.com`は、Route 53に登録されて *いません。*
- `myhub.link` に短いリンクが必要です

#### レシピ：

- Route 53で `myhub.link` を登録して設定します。
- ルート53で *internal domain* を登録して設定します。 これは任意の名前にすることができ、ユーザーには表示されません。 例： `mysite-internal.com`.
- Route 53で *email domain* を登録して設定します。 これは送信メールに使用されます。 既存のメールプロバイダーがある場合は、カスタムメールドメインは必要なく、内部ドメインを指定できます。 例えば `mysite-mail.com`.
- スタックを作成するときは、以下を指定します。
  - **Site Domain Name**: `hub.mysite.com`
  - **Site is Set Up On Route 53**: `No`
  - **Internal Domain**: `mysite-internal.com`
  - **Short Link Domain**: `myhub.link`
  - **Outgoing Email Domain**: `mysite-mail.com`
  - **Outgoing Email Subdomain Prefix**: `mail`
- [既存のドメインを使用する](./hubs-cloud-aws-existing-domain.md) の SSL 証明書のステップに従ってください。
