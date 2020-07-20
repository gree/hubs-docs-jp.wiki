---
id: hubs-cloud-aws-updating-the-stack
title: スタックの更新
sidebar_label: スタックの更新
---

スタックの更新を実行することで、Hubsのスタックのさまざまな設定を変更できます。 これらの変更を行うときに、ダウンタイムは発生しません。 スタックを更新するには：

- CloudFormationコンソールでスタックを選択します
- Stack Actions -> Update Stack に行きます
- 「Use the existing template」を選択します
- パラメータの選択を確認し、「Update」を選択します

スタックの更新でできることの例：

- サーバーの数とタイプを変更する
- Hubsをオフラインモードに切り替えてコストを節約する（およびURLにリダイレクトする）
- 1か月のデータベース予算を追加または変更するか、ストレージ制限を調整します
- Application Load Balancerを追加または削除する
- データベースの自動一時停止を無効または有効にする
- データベースの最大ACU容量を変更する
- サーバーが使用するSSHキーペアを変更する

スタックが作成された後に **更新または変更してはいけない**項目は以下の通りです:

- ドメインまたはメール設定
- **Restore from Backup** 項目下のすべて（バックアップから復元するには、 [バックアップと復元](./hubs-cloud-aws-backup-and-restore.md) を参照してください）
- **Advanced** 項目下のすべて
