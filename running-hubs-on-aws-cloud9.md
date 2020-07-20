---
id: running-hubs-on-aws-cloud9
title: AWSクラウドでのハブの実行
---

問題：https://github.com/mozilla/hubs/issues/411

- 新しい環境を作成します。 糸は時々大量のメモリを消費する可能性があるため、少なくともm3.mediumインスタンスが必要になるでしょう。
- nodejsをアップグレード: `$ nvm install 9`
- [Yarnをインストール](https://yarnpkg.com/en/docs/install#centos-stable)
- 実行 `$ git clone https://github.com/mozilla/hubs`
- Hubsをセットアップ：
  - `$ cd hubs`
  - `$ yarn install`
- `webpack.config.js` を編集してCloud9のHubsを構成する
  - `https` を `devServer` の下で `false` に設定する
  - `disableHostCheck: true` を `devServer` に追加
- `$ yarn start` を実行する
- [Preview]メニュー項目をクリックしてから[Preview Running Application]をクリックして、実行中のアプリをプレビューします

Hubsのランディングページの部屋作成ダイアログは、AWSドメインからアクセスできない Reticulum サーバーと通信しようとするため、機能しないことに注意してください。

`https://ENVIRONMENT_ID.vfs.cloud9.REGION_ID.amazonaws.com/hub.html?allow_multi&room=test-cloud9`

また、独自に設定および構成しない限り、Cloud9インスタンスは、デフォルトで音声およびデータ転送にWebRTCサーバーを使用することに注意してください。