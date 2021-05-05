---
id: hubs-cloud-aws-costs
title: AWSのコスト計算
sidebar_label:コスト見積と最適化
---

HubsはAWSのコストを最小限に抑えるように設計されています。 主な料金は、使用するEC2インスタンス、サーバーレスの時間単位のデータベースコスト、EFSストレージ、Cloudflareに切り替えない場合（下記を参照）、データ転送コストです。

Hubsを使用すると、AWSのコストが表示されます。

- EC2インスタンス：スタック構成では、使用するインスタンスの数を選択できます。デフォルトでは、単一のt3.microが必要です。 この記事の執筆時点では、$8/月 かかります。
- [Aurora serverless](https://aws.amazon.com/rds/aurora/pricing/) データベース: データベースの使用に課金されます。 この記事の執筆時点では、1時間あたり0.12ドルが使用されており、最も近い10分に四捨五入されています。 スタック構成でデータベースの自動一時停止を有効にしている場合（デフォルト）、訪問者がサイトにアクセスしているときにのみデータベースに料金がかかります。 過度のデータベースコストが心配な場合は、スタック設定で予算を設定すると、予算を超えた場合にスタックが自動的にオフラインモードになります。 （データベースを含むすべてのサーバーをシャットダウンします）
- [EFS](https://aws.amazon.com/efs/pricing/) ストレージ: アップロードされたシーンとアバターの保存に請求されます。 この記事の執筆時点では、 約 $0.30/GB、30日間アクセスされていないデータは $0.10/GB です。
- [Cloudfront](https://aws.amazon.com/cloudfront/pricing/) でのデータ転送コスト。
- 画像のサイズ変更、ビデオトランスコーディングにはさまざまなLambdaが使用されています。 例えば、 [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing) の対象ですが、フリー層レベルを超えることはめったにありません。
- また、Route 53ドメインごとに$ 1 /月 とデータベースシークレットに対して$ 0.40 /月 を支払うことになります。

CDNをCloudflareに切り替えると、データ転送料金を大幅に節約できることに注意してください。 HubsのAdmin Consoleで、[Data Transfer]ページに移動して方法を確認します。

デフォルトよりも高い容量の設定で実行している場合を除き、あまりする必要はありませんが、コスト削減を最大化したい場合、スタックの更新を実行して、スタックを使用していないときに「オフライン」モードに切り替えることができます。

コストを見積もるには、[Single Server, Personal](https://calculator.s3.amazonaws.com/index.html#r=IAD&key=files/calc-780fd694890a75cdb1b295a77845c3ecb31ba889&v=ver20191121vC) deploymentと、 [Multi-Server, Enterprise](https://calculator.s3.amazonaws.com/index.html#r=IAD&key=files/calc-c29e6ec8edcd38e7bd01b3e9284863f4f5fed318&v=ver20191121vC) deployment用のAWS計算機の見積もりをご覧ください。
