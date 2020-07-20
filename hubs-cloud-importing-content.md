---
id: hubs-cloud-importing-content
title: コンテンツのインポート
sidebar_label: コンテンツのインポート
---

Hubs Cloudにインポートできる2つの形式は **avatars (アバター)** と **scenes (シーン)**です。 アバターは、ロボット、人間、そしてアヒルような訪問者が着用する事ができる3Dフィギュアです。そして、シーンはルーム用のインテリアや景観等を視覚的に見せる3D環境です。

Mozillaは、あなたのHubsの初期コンテンツとしてインポートできる多くの [Asset Packs](./hubs-cloud-asset-packs.md) を提供しています。 さらに、作成したカスタムコンテンツを

hubs.mozilla にインポートするか、[](https://hubs.mozilla.com)ハブで利用可能な [Scene Editor](./hubs-cloud-enable-scene-editor.md) などのツールを使用する事ができます。 シーンエディターの詳細については、 [Spokeドキュメント](http://hubs.local:3000/docs/docs/spoke-creating-projects.html)[^1] を参照してください。</p> 



### 管理者インポートツール

コンテンツのインポートを開始するには、Admin Consoleから\[Import Content\](コンテンツのインポート)ツールに移動します。 管理コンソールへのアクセス方法を覚えていない場合は、 [Hubs Cloudスタートガイド](./hubs-cloud-getting-started.md) を参照してください。

![Hubs Cloudインポートコンテンツ](img/hubs-cloud-import-content.jpeg)

インポートしたら、インポートするURLを指定する必要があります。

![Hubs CloudインポートコンテンツURL](img/hubs-cloud-import-content-url.jpeg)

カンマで区切られたURLを他のハブのシーンやアバターに入力することができます ([example scene](https://hubs.mozilla.com/scenes/rWgv5zN/winter-cheer), [example avatar](https://hubs.mozilla.com/avatars/PcJ8Sxb))。 または、 [アセットパック](./hubs-cloud-asset-packs.md) へのリンクを指定することもできます。

コンテンツURLを指定すると、インポートする予定のコンテンツのプレビューが表示されます。 次に、特定のアイテムを除外するか含めるかを選択し、特別なタグを設定できます。

![Hubs Cloud Import Content UI](img/hubs-cloud-import-ui.jpeg)

準備ができたら、\[Import\] (インポート)ボタンをクリックしてコンテンツのインポートを開始します。



### 特別なタグ

また、Hubsが使用できるように、インポートされたアイテムに適切なタグを設定する必要があります。

- デフォルトで新規訪問者で使用できるように、最低でも１つの **Default**アバターをインポートしましょう。
- デフォルトで新しいルームが持てるように、最低でも１つの**Default**シーンをインポートしましょう。
- 訪問者がリスキンしやすくなるように、最低でも１つの **Base**アバターをインポートしましょう。
- 任意で １つ以上のアイテムに**Feature**を設定し、それらのアイテムが訪問者に見つけやすくしましょう。

特殊タグの詳細については、 [コンテンツの管理](./hubs-cloud-managing-content.md) を参照してください。



### インポートされたコンテンツの更新

インポートしたコンテンツを更新するには、もう一度インポートします。 以前に同じコンテンツをインポートしたことがある場合、Hubs内の既存のアバターまたはシーンは、インポートされたコンテンツの最新バージョンでインプレースで更新されます。



[^1]:    
    'Spoke' は [hubs.mozilla.com](https://hubs.mozilla.com)の Scene Editor で使用される Mozilla 商標の名前です。
