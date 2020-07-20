---
id: hubs-cloud-custom-clients
title: カスタムクライアントの作成と展開
sidebar_label: カスタムクライアント
---

Hubs Cloudで作業中のHubsを作成した場合。 [リポジトリ](https://hubs.mozilla.com) をクローンすることで、 [Hubsクライアント](https://github.com/mozilla/hubs)のカスタムバージョンを簡単に作成およびデプロイできます。

カスタムクライアントで作業する場合、コードをGitにある`hubs-cloud` [branch](https://github.com/mozilla/hubs/tree/hubs-cloud)ブランチをベースにして下さい、これは、Hubs Cloud サーバーと互換性のあるクライアントの変更があるブランチになります。 サーバーのアップグレードが発生した場合(約１ヶ月に１回)、このブランチの最新の変更点とマージする必要があります。 アップグレードによる変更は、ブランチのマージされたPRに表示されます。

```bash
git clone https://github.com/mozilla/hubs
cd hubs
git checkout hubs-cloud
```

Hubsリポジトリのクローンが作成されたので、いくつかの依存関係をインストールする必要があります。 最初に[Node JS](https://nodejs.org/en/) がインストールされている必要があります。 次に、Husの依存関係をインストールします。 `package-lock.json`ファイル内のモジュールのバージョンを常に使用できるように、`npm install`の代わりに`npm ci`を使用することをお勧めします。

```bash
npm ci
```

Hubs Cloudスタックに対してクライアントを実行してコードをデプロイするには、認証する必要があります。 `npm run login` を実行し、認証の指示に従ってください。

```bash
npm run login
```

ログインすると、 `npm start` でローカル開発サーバーを起動できます。 ローカル開発サーバーは自動的にjavascriptプロジェクトを再構築し、変更時にページを更新します。 また、すべてのAPIリクエスト、ゲーム/音声ネットワーク、および管理パネルで設定された設定を取得するためにHubsクラウドサーバーに接続します。

```bash
npm start
```

クライアントのコードに変更を加えたら、 `npm run deploy` コマンドを使用して変更をHubs Cloudスタックにデプロイできます。 それが完了すると、変更がサイトに反映されます。

```bash
npm run deploy
```

> 注意: デプロイを実行するときは、webpack-dev-server (`npm start`) が **実行されていない**ことを確認してください。 これにより、ビルドプロセスで競合が発生する場合があります。

Hubsクライアントをいつでも元に戻したい場合は、クライアントのアップストリームバージョンを使用してください。 `npm run undeploy` を実行します。

```bash
npm run undeploy
```
