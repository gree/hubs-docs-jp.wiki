---
id: hubs-cloud-do-quick-start
title: DigitalOcean クイックスタート
sidebar_label: DigitalOcean クイックスタート
---

Hubs Cloud DigitalOceanは、 [DigitalOcean Marketplace](https://marketplace.digitalocean.com/apps/hubs-cloud-personal) にあります。

1. まず、Hubs用に [新しいプロジェクトを作成](https://cloud.digitalocean.com/projects/new) する必要があります。

2. 2つの登録ドメインネームが必要です、1つはHubs用、1つは短いルームリンク用に使います 。 短いリンクには .link ドメインを使用することをお勧めします。

3. 可能であれば。 2つのドメインをDigitalOceanプロジェクトに追加します。 [ネットワークに追加し、](https://cloud.digitalocean.com/networking/domains) プロジェクトビューの「Move Resources」ボタンを使用してプロジェクトに移動します。
    - これにより、必要なDNSレコードを自動的に追加することができます。
    - そうでない場合は、必要なDNSレコードを手動で追加する必要があります。 セットアッププロセスで、追加するレコードが指示されます。

4. Hubs Cloudはメールのマジックリンクを使用してログインします。 これらのメールを送信するには、メールプロバイダからSMTP接続情報が必要です。
    - ファイアウォールのブロックを防ぐために、 [SendGrid](https://www.sendgrid.com) とポート 2525 を使用することをお勧めします。 SMTPでSendGridを使用するには、アカウントを作成し、 [SMTP Integration](https://app.sendgrid.com/guide/integrate/langs/smtp) に移動してSMTPユーザ名とパスワードを取得します。

5. アップロード、アバター、シーンのストレージを追加したい場合は、ブロックストレージボリュームをアタッチする必要があります。

6. [ writable DigitalOcean API tokenを作成](https://cloud.digitalocean.com/account/api/tokens/new)。 このトークンは、DNS、ファイアウォールなどの設定に必要となります。
    - トークンは** 保存されず**、Hubsが終了したらアカウントから削除できます。

7. DigitalOcean Marketplace経由で[Droplet](https://marketplace.digitalocean.com/apps/hubs-cloud-personal) を作成します。 テストする分には$5のdropletで十分動作します。 より多くのユーザーをサポートするには、より大きな droplets が必要になります。 アルファ段階では、我々の方からの推奨事項はありません。実験を行い、何が良い結果をもたらしたか我々にご連絡をお願いします！

8. droppletが開始されたら、SSHはrootとしてセットアッププロセスを完了します。 例:`ssh root@x.x.x.x` dropletのIPアドレスは、DigitalOceanのダッシュボードのdroplet詳細ページの上部にあります。 dropletを作成する際に認証を設定する方法に応じて、あなたに与えられた1回のパスワードを入力するか、単に事前設定されたsshキーを使用する必要があります。

9. ログインすると、Hubs Cloudのセットアップウィザードが自動的に開始されます。 これにより、Hubs Cloudインスタンスを起動して動作させるために必要なすべてのステップを説明します。 セットアップ中に入力した設定を変更する必要がある場合や、その他の理由で終了した場合は、`/opt/polycosm/setup.sh`を実行して再実行することができます。

DigitalOcean は現在、 プレリリース**alpha版** です。 問題が発生した場合は [Hubs Support](mailto:hubs@mozilla.com) に報告してください。
