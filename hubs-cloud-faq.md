---
id: hubs-cloud-faq
title: Hubs Cloud よくある質問
sidebar_label: よくある質問
---

## Personal と Enterpriseはどう違うのですか?

- デフォルトのPersonalは低いコストです。 デフォルトのEnterprise は高コストですが、データベースの一時停止が発生しないなどのサイトの性能が向上しています。
- 主な違い: Enterpriseは複数のサーバーを許可します。 一つが突如ダウンしても、他のものが引き継ぎます。 Personalは1つのサーバーのみを許可します。
- それ以外は、提供すれているオプションは同じで、サーバーあたりのコストも同じです。 Personalでも高価でスケーラブルな単一サーバーになるように構成することができ、その逆も可能です。

## サーバのサイズを t3.micro から c4.large に変更する方法

[スタックの更新](./hubs-cloud-aws-updating-the-stack.md)ドキュメント を確認してください。

## 実行中のサーバーの数を変更できますか?

はい、Enterpriseでは可能です。 [スタックの更新](./hubs-cloud-aws-updating-the-stack.md).

Personalの方はできません。

## ドメインやメールの設定(myhubssite.comからhubs.myhubssite.comに変更するなど)を変更できますか?

いいえ、現在のスタックを削除して、それらの設定で作り直す必要があります。

## Hubsの「Restore from Backup」または「Advanced」設定を更新できますか？

いいえ、現在のスタックを削除して、それらの設定で作り直す必要があります。

## Hubs CloudはAWSにいくらかかりますか？

**推定** ガイドをご覧ください: [推定コストチャート (アルファ)](./hubs-cloud-aws-estimated-cost-charts.md)

## 聞きたい質問が無いですか？

Hubsについて質問がある場合は、 [Hubsよくある質問](./hubs-cloud-faq.md) を参照してください。

Hubs CloudをAWSにデプロイすることについて質問がある場合は、 [AWSトラブルシューティングガイド](./hubs-cloud-aws-troubleshooting.md) を参照してください。
