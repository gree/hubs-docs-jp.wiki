---
id: hubs-cloud-aws-quick-start
title: AWSクイックスタート
sidebar_label: AWSクイックスタート
---

1. AWSでアカウントを作成し、コンソールにログインします。
2. ハブ用にRoute 53に新しいドメイン名を登録し、ルームの短いパーマリンク用にRoute 53に別のドメイン名を登録します。 我々はパーマリンクドメインに `.link` TLDを使用することを推奨します。 そうすれば、Hubsが `myhub.com` の場合、パーマリンクドメインは `myhub.link`になります。 スタックの作成時にドメインを指定する方法の詳細については、 [ドメインレシピ](./hubs-cloud-aws-domain-recipes.md) を参照してください。
3. 右上のコンソールを、スタックをデプロイするリージョンに設定します。
4. EC2コンソールで、新しいSSHキーペアを作成し、秘密鍵を保存します。 サーバーにアクセスするには、これが必要です。
5. https://hubs.mozilla.com/cloudに移動し、デプロイするHubs Cloud製品を選択します。
6. 価格を確認してから、「Continue to Subscribe」、ライセンスを受け入れ、「Continue to Configuration」、リージョンを選択、「Continue to Launch」、「Launch」の順に進みます。
7. CloudFormationで、[Next]をクリックしてスタック作成フォームを取得します。
  - ドメインパラメータの場合：
    - ステップ 2 からルート 53 でスタック用の新しいドメインを作成した場合、`Domain Name`、`Internal Domain Name`、`Outgoing Email Domain`にメインドメイン (例: `myhub.com`) を指定し、`Short Link Domain Name`にショートリンクドメイン (例: `myhub.link`) を指定します。 そして、`Yes - My domain is set up on Route 53.`を選びます。
    - または、 [ドメインレシピ](./hubs-cloud-aws-domain-recipes.md) の指示に従ってください
  - ステップ4から `キーペア` を選択してください
  - `Restrict SSH Access`の設定を選択してください
  - 他のオプションを確認するか、デフォルトのままにします。 これらのほとんどは後で[Stack Update](./hubs-cloud-aws-updating-the-stack.md)で更新することができます 。
  - AWSルート53ではない既存のドメインを使用している場合。 いくつかの追加手順を実行する必要があります -- [既存のドメイン](./hubs-cloud-aws-existing-domain.md) の使用を参照してください。
8. スタックの初期化には約20〜30分かかります。
9. スタックが `Administrator Email Address`に作成されている間、確認メールが届きます。 そのアドレスを確認するために必ずクリックしてください
10. スタックが作成された後：
  - プライマリドメインでサイトにアクセスします。 20秒か30秒後にはアップされているはずです。
  - `Administrator Email Address` でログインします。 Hubs Cloud管理コンソールが表示されます。
  - セットアッププロセスを続行します。 ドキュメンテーションは、 [Hubs Cloud](./hubs-cloud-getting-started.md) ガイドにあります。
