---
id: hubs-cloud-accessing-servers
title: SSHアクセス
sidebar_label:
  上級者:SSHアクセス
---

SSH 経由でサーバーにアクセスするには、 [Admin Console](./hubs-cloud-getting-started) で **Server Access** を選択し、ガイドに従います。 デフォルトで2要素認証(2FA)が設定されているため、サーバーに接続するには、Google認証システムのようなアプリケーションがインストールされた2FAデバイスが必要です。

サーバーは [Ubuntu 18.04 Bionic Beaver](http://releases.ubuntu.com/18.04/) で実行されています。

### Biome Services

Hubs Cloudに必要なサービスは、[Chef Habitat](https://www.habitat.sh/)のコミュニティ配布版である[Biome Supervisor](https://biome.sh/en/)インストール、管理、監修を行っています。 Biomeの仕組みを理解するために、 [Chef Habitat Guide](https://www.habitat.sh/docs/using-habitat/) を読むことができます。

Biomeコマンドラインツールは `bio`で、サービスは `hab` ユーザーの下で動作します。

#### ログ記録

ログはjournaldに送信されます。 ログを追跡するには、 [`journalctl`](https://www.freedesktop.org/software/systemd/man/journalctl.html) を使用できます。

```
journalctl -u hab -f
```

#### サービスの管理

実行中のサービスのリストを表示するには、rootとして次のようにします。

```
bio sup status
```

`biosvc start` および `biosvc stop` でサービスを開始/停止することができます。 チャンネルからの切断やアップデートが阻害されるため、`bio svc load` または `bio svc unload` を使用して **サービスのロードとアンロードを行わないでください。**
