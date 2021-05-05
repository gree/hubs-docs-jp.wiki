---
id: hubs-cloud-adding-administrators
title: 管理者の追加
sidebar_label: 管理者の追加
---

Hubsの管理者には、完全なアクセス権があります。 以下の操作が実行可能です：

- [Admin Console](./hubs-cloud-getting-started) にアクセスして、システム設定とアプリの設定を更新できます。
- [コンテンツライブラリの管理](./hubs-cloud-managing-content) と [コンテンツのインポート](./hubs-cloud-importing-content)。
- [シーンエディター](./spoke-creating-projects) にアクセスして、設定に関係なく新しいシーンを作成および公開できます。

他のアカウントに管理アクセスを割り当てるには、アカウントIDを取得し、Admin Consoleで管理者権限を割り当てる必要があります。

### アカウントID検索

Hubs Cloudは、個人を特定する情報をデータベースに保存しません。 別のユーザーのアカウントIDを取得して管理者にするには、次の手順を実行する必要があります。

- ホームページの「サインイン」リンクからアカウントにログインします。
- 部屋のページに移動するか、新しい部屋を作成します。
- ブラウザの開発者ツールを開きます。  [Chromeでのやり方](https://developers.google.com/web/tools/chrome-devtools)  [Firefoxでのやり方](https://developer.mozilla.org/en-US/docs/Tools)
- コンソールログの最初の辺りにある`Logged into account XXXXXXXXXXXXXXX`のようなログを探して下さい。 `XXXXXXXXXXXXXXX` の部分は一連の数字になっています。 これはアカウントIDです。
- このアカウントIDを共有しても安全です。自分のアカウントIDを持っている他のユーザーは、共有されたアカウントIDのアクティビティへのアクセスや可視性を得ることはありません。

### 管理アクセスの許可

アクセス権を付与したいアカウント ID をお持ちの場合は、Admin Consoleの **Account** セクションに移動します。

![ハブクラウドアカウント](img/hubs-cloud-accounts.jpeg)

そこから管理者に変更したいアカウントIDを **Search IDD** に入力し、 Edit:をクリックします。

![Hubs Cloud Findアカウント](img/hubs-cloud-find-account.jpeg)

次に、アカウントを **Is admin** に設定し、 **Save** をクリックします。

![Hubs Cloud Select管理者](img/hubs-cloud-select-admin.jpeg)
