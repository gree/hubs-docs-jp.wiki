---
id: hubs-cloud-enable-media-browser
title:
  レシピ:サードパーティ統合
sidebar_label:
  レシピ:サードパーティ統合
---

Hubsには、訪問者がメディアブラウザを使用してルームにスポーンするための有用なコンテンツを検索するための統合機能が含まれています。 [Sketchfab](https://www.sketchfab.com) や [Google Poly](https://poly.google.com.) など、さまざまなサイトや検索エンジンの組み込みサポートがあります。 ツイートして、Hubsから直接コンテンツを共有することもできます。

![ハブクラウドメディアブラウザ](img/hubs-cloud-media-browser.jpeg)

ただし、これらのさまざまなコンテンツタブをハブで有効にする前に、統合を有効にするために必要なAPIキーを追加する必要があります。

[Admin Console](./hubs-cloud-getting-started) で、 **Server Settings** (サーバー設定) を選択します。

![ハブクラウド ](img/hubs-cloud-server-settings.jpeg)

ここで **API Keys** 下にこれらの機能を有効にするために設定できる次のキーが見つかります。

### Google Poly

キーを取得するには、 [Google Poly API ガイド](https://developers.google.com/poly/develop/api) を参照してください。

### Sketchfab

[Sketchfab](https://www.sketchfab.com) アカウントを作成し、 [APIトークンを探します](https://help.sketchfab.com/hc/en-us/articles/202600683-Finding-your-API-Token)。

### GIF

無料の API キーを取得するには、 [Tenor GIF API](https://tenor.com/gifapi) にサインアップしてください。

### ビデオ & イメージ

[Azure Cognitive Services](https://azure.microsoft.com/en-us/services/cognitive-services/) のアカウントを作成し、 [Bing Video Search API](https://azure.microsoft.com/en-us/services/cognitive-services/bing-video-search-api/) と [Bing Image Search API](https://azure.microsoft.com/en-us/services/cognitive-services/bing-image-search-api/) を有効にします。

注:これらのAPIは、月額1000件以上のトランザクションからは **無料** ではありません。 AzureアカウントのHubsによる使用量に対して課金されます。

### Twitch

[Twitch Developer](https://dev.twitch.tv/) としてサインアップし、 [Client ID](https://dev.twitch.tv/docs/v5) を取得します。

### ツイッター

訪問者に彼らが撮影したビデオや写真をツイートさせるため。 [Twitter Developer](https://developer.twitter.com/) としてサインアップし、access tokensとSecretを取得するアプリケーションを作成します。

### 分析とエラーログ

[Google Analytics](https://analytics.google.com/analytics/web/) トラッキングIDと [Sentry](https://sentry.io/welcome/) DSNを追加して、集約されたページトラッキングとエラーレポートを有効にします。 ルーム、アバター、シーンの識別子を含む完全なURLは分析サービスに送信されないことに注意してください。
