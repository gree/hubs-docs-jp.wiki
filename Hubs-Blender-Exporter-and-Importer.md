このドキュメントは原作 [Hubs Blender Exporter and Importer](https://github.com/MozillaReality/hubs-blender-exporter/) のドキュメントを翻訳したものです。  
This document is a translation of the original [Hubs Blender Exporter and Importer](https://github.com/MozillaReality/hubs-blender-exporter/). Please refer to the original for the latest information.

# Hubs Blender Exporter and Importer

このアドオンは glTF 2.0 エクスポーターを拡張して `MOZ_hubs_components` と `MOZ_lightmap` 拡張をサポートし、[Mozilla Hubs](https://hubs.mozilla.com) の glTF アセットにビヘイビアを追加できるようになります。

[![Test](https://github.com/MozillaReality/hubs-blender-exporter/actions/workflows/test.yml/badge.svg)](https://github.com/MozillaReality/hubs-blender-exporter/actions/workflows/test.yml)
[![Publish](https://github.com/MozillaReality/hubs-blender-exporter/actions/workflows/publish.yml/badge.svg)](https://github.com/MozillaReality/hubs-blender-exporter/actions/workflows/publish.yml)

# インストール方法

最新の[リリース](https://github.com/MozillaReality/hubs-blender-exporter/releases)から [add-onのzipファイル(io_hubs_addon.zip)](https://github.com/MozillaReality/hubs-blender-exporter/releases/download/v1.0.0/io_hubs_addon.zip)をダウンロードしてください。

<img alt="select add-on zip file" src="https://user-images.githubusercontent.com/837184/204576860-316b32de-8654-48a7-b9a7-3c0de1c1b652.png" width=685px height=330px />

Blenderで `Edit > Preferences > Add-ons`
「Install」をクリックし、最新リリースの zip ファイルを選択します。

<img width="780" alt="in blender prefs install addon" src="https://user-images.githubusercontent.com/4493657/102955927-dcc56900-448b-11eb-8bfa-07e68b31cffd.png">

「Generic: Hubs Blender Addon」をチェックして、有効になっていることを確認します。

<img width="494" alt="hubs blender add-on installed" src="https://user-images.githubusercontent.com/4493657/102956859-c9b39880-448d-11eb-9f02-2f529f14c139.png">

# コンポーネントの追加

コンポーネントを追加するには、コンポーネントを追加したいもののプロパティパネルの「Hubs」セクションに移動します。現在、コンポーネントの追加は Scenes, Objects, Bones, Materials でサポートされています。

<img src="https://user-images.githubusercontent.com/130735/84547528-97440a00-acb8-11ea-9f07-24c919796a3c.png" width="300px"/>

「Add Component」をクリックし、追加したいコンポーネントをリストから選択します。現在編集中のオブジェクトタイプに適したコンポーネントで、まだ追加されていないものだけが表示されます。

# ライトマップの使用

ライトマップを使用するには、`Add > Hubs`メニューから`MOZ_lightmap`ノードを作成し、`Lightmap`入力に画像テクスチャをフックします。ライトマップに使用するUVセットは、Blenderの他のテクスチャと同じように、`UV Map` ノードを使用してコントロールします。

![lightmap node](https://user-images.githubusercontent.com/130735/83931408-65c7bd80-a751-11ea-86b9-a2ae889ec5df.png)

Note that for use in Hubs, you currently **MUST** use the second UV set, as ThreeJS is currently hardcoded to use that for lightmaps. This will likely be fixed in the future so the add-on does not enforce this.

Hubsで使う場合、
現在、2番目のUVセットを **使用しなければならないことに注意** してください。これは将来的に修正される可能性が高く、アドオンがこの方向を強めていくことはありません。

![setting bake UV](https://user-images.githubusercontent.com/130735/83697782-b9e96b00-a5b4-11ea-986b-6690c69d8a3f.png)

# エクスポート

このアドオンは、公式のglTFアドオンと連動しているので、エクスポートはglTFアドオンを通して行われます。
File > Export > glTF 2.0 を選択し、``Extensions`` の下で ``Hubs Components`` が有効になっていることを確認します。

![gltf export window](https://user-images.githubusercontent.com/130735/84547591-be9ad700-acb8-11ea-8c58-7b1104f0a3a7.png)

# Hubs にインポートする

シーンファイルを使用する最も簡単な方法は、Spoke [プロジェクト作成ページ](https://hubs.mozilla.com/spoke/projects/create) で、_Import From Blender_ を選択します。

<img width="710" alt="Screenshot 2021-10-31 at 14 05 21" src="https://user-images.githubusercontent.com/303516/139588457-8d9d7835-6101-4cfc-886b-ad3e86c37846.png">

Blenderからシーンを公開するダイアログが表示され、GLBファイルとシーンのサムネイル画像をアップロードすることができます。

<img width="826" alt="Screenshot 2021-10-31 at 14 31 44" src="https://user-images.githubusercontent.com/303516/139588871-ca440552-a270-4feb-9208-65b65ee02b4a.png">

また、GLBファイルを使用して、既存のHubsルームのシーンを直接置き換えることも可能です。これは、ルーム設定 > シーンを変更 > カスタムシーンに進み、GLBファイルのURLを入力することで行います。この場合、ファイルはすでにオンラインストレージプロバイダーにアップロードされていることが前提です。

# 開発

## コード補完

Blender Python API のコード補完を有効にするには、[Fake Blender Python API module collection](https://github.com/nutti/fake-bpy-module/)をインストールすることができます。モジュールはリポジトリのルートから `setup.sh` スクリプトを使用してダウンロードするか、[pip](https://github.com/nutti/fake-bpy-module/#install-via-pip-package) を使用してダウンロードすることができます。


## コードスタイル

このリポジトリは、Python ファイルの [PEP8](https://peps.python.org/pep-0008/) のスタイル規約に従っています。
VSCode を使用している場合、このリポジトリは保存時にすべての python ファイルを自動整形する設定を既に含んでいます。
VSCode を使用していない場合は、おそらくお気に入りのエディタで同様の設定を追加することができます。
私たちは他のエディタ用の設定を喜んで追加しますので、あなたのエディタの設定を含めたい場合は、遠慮なくPRを開いてください。

また、コードベース全体をフォーマットする `format.py` という python スクリプトも用意されています。
PRを送る前にこのスクリプトを実行することで、すべての新しいコードがPEP8に従っていることを確認することができます。

PythonスクリプトとVSCode設定の両方は、フォーマットするために[autopep8](https://pypi.org/project/autopep8/)コマンドラインツールに依存しているので、あなたのシステムにインストールされていることを確認してください。

## アドオン開発

アドオンをインストールすることなく、チェックアウトフォルダから直接アドオンをロードできることは、開発中に便利なことかもしれません。これには2つの方法があります。

- ### Blender ユーザーの scripts ディレクトリを上書きする
  コンソールから Blender ユーザースクリプトディレクトリを上書きして、アドオンリポジトリを指定することができます。

**MacOS**

`BLENDER_USER_SCRIPTS=full_path_to_/hubs-blender-exporter /Applications/Blender.app/Contents/MacOS/Blender`

**Linux**

`BLENDER_USER_SCRIPTS=full_path_to_/hubs-blender-exporter blender`

- ### アドオンを Blender ユーザースクリプトのディレクトリにシンボリックリンク(Symlinking)
  Blender の現在の Python scripts ディレクトリに `full_path_to_/hubs-blender-exporter/addons/io_hubs_addon` を指すシンボリックリンクを作成することが可能です。この方法で、そのディレクトリにある他のアドオンも読み込むことができます。

**MacOS and Linux**

`ln -s full_path_to/hubs-blender-exporter/addons/io_hubs_addon full_path_to/blender_user_scrips_dir`

現在の Blender ユーザスクリプトは、Preferences -> File Paths -> Scripts で設定または確認することができます。

# Debugging

アドオンコードは PyCharm または VSCode でデバッグすることができます。

- [Debug with PyCharm](https://code.blender.org/2015/10/debugging-python-code-with-pycharm) **NOTE:** If you are using Blender 2.80+, you need the [updated debugger script](https://github.com/ux3d/random-blender-addons/blob/master/remote_debugger.py)
- [Debug with VSCode](DEBUGGING.md)

#  継続的インテグレーション(CI)のテスト

ローカルでテストを実行するために、あなたのシステムに、目的のバージョンのBlenderを起動するパスにblenderの実行ファイルがあるはずです。
最新バージョンの[Yarn](https://yarnpkg.com/en/)がインストールされている必要があります。
このリポジトリのフォルダで、 ``yarn install`` を実行し、 ``yarn run test`` を実行します。



# 1.0.0リリース!

[original](https://github.com/MozillaReality/hubs-blender-exporter/releases/tag/v1.0.0)


このリリースには以下が含まれます。

- コードコンポーネントをベースとした新しいアドオンアーキテクチャにより、コンポーネントの機能をよりコントロールし、より簡単に拡張できるようになりました。既存のコンポーネントはすべてこの新しいアーキテクチャに移行され、最新の安定版 0.0.15 からこのバージョンにアップグレードしても、すべてがまったく同じように動作するはずです。新しいコンポーネント・アーキテクチャと開発の始め方についての詳しい情報は、[Wiki](https://github.com/MozillaReality/hubs-blender-exporter/wiki)をご覧ください。

- コンポーネントのギズモのサポート。統一されたギズモAPIを使用するいくつかのコンポーネントに対してギズモを用意しました。また、誰でも簡単に新しいギズモを作成できるように、ツールスクリプトを追加しました

- 多くのユーザビリティとUIの改善：アイコンを使った新しいメニュー、フィードバック付きのより良いコンポーネントパネル、フィルター付きのオブジェクトピッカー、ドロップダウンリストからのアニメーション選択、マイグレーション結果を通知するためのマイグレーションパネル

- すべてのコンポーネントでボーンをサポート。すべてのコンポーネントをボーンに追加できるようになりました。
以前のアドオンバージョンとの完全な互換性を保つためのマイグレーションサポート。以前のアドオンバージョンで作成されたブレンドファイルを本リリースで開くと、自動的にマイグレーションが行われます。また、考えられる問題を知らせるための移行パネルが追加されました。

- ブレンドファイルのリンク/アペンドに対応しました。コンポーネントが以前のアドオンバージョンを使用している場合、それらは移行され、レポートウィンドウにコンフリクトの可能性があるものが表示されます。

- 新しいコンポーネントメニュー。カテゴリがより分かりやすくなり、アドオンの環境設定で行数をカスタマイズできるようになりました。

- 新しいリフレクションプローブベイクとユーザビリティの更新：ベイクハングの修正、コンポジターの有効化/無効化のサポート、グローバル/ローカルプローブ設定、ブレンドファイルへのベイクの保存、その他多くの修正を行いました。リフレクションプローブの設定と使用がより簡単になりました。

- コンポーネントでのシェイプキーとアニメーションNLAトラックピッキングに対応。

- 新しいHDRパイプラインとブルームのサポート

- オーディオ設定のオーバーライドに対応

- Github Actionsを使用したCI linting、テスト、パブリッシュ。アクションはこちらで確認できます: [https://github.com/MozillaReality/hubs-blender-exporter/actions](https://github.com/MozillaReality/hubs-blender-exporter/actions)

- PEP8 フォーマット。すべてのコードはPEP8に準拠するように再フォーマットされ、貢献したすべてのコードが正しくフォーマットされていることを確認するためにGitHub linterアクションが追加されました。

- エクスポート時に "カスタムプロパティ" が有効な場合、エクストラから Hubs プロパティを除外

- Blender LTS 2.93, 3.3.1 および最新の安定版 3.4.0 に対するエクスポートテストを実施しました。将来的には、サポートされる LTS と最新の安定版に対するテストを常に用意する予定です。

- 新しいアドオンフォルダ構造。新しいアドオンアーキテクチャ、サポートスクリプト、アセットをサポートするために構造が変更されました。

