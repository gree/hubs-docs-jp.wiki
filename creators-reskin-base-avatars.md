---
id: creators-reskin-base-avatars
title: アバターをリスキンする
---

アバターの作成にどこまで手間をかけたいかにもよりますが、単純に既存のロボットアバターを自分のテクスチャマップで塗ったり、独自の３Ｄモデルを作成するかを選択できます。

## 独自のカスタムアバタースキンを作成する

Hubsでカスタムアバターをすばやく簡単に作成する方法は、画像エディターまたはテクスチャリングツールを使用してカスタムスキンを作成することです。 我々は[Getting Started Tutorial](https://docs.google.com/document/d/1K1Eos1sjqN4N9lPlYQfvU53v8f1HxmdTZRjH4RLrGq8/edit) を用意しており、最初のアバタースキンの作成をお手伝いします。

次のリソースを使用できます。

* [Quilt](https://tryquilt.io/) - Hubsチームが簡単に組み合わせたデフォルトのHubsロボットアバターを素早くスキニングするツール。

* [Photoshop PSDテンプレート](Photoshop) - カスタムHubsのベースカラースキン用Photoshopテンプレート。 また、 [Robot OBJ/MATファイル](https://github.com/j-conrad/hubs-avatar-pipelines/tree/master/Other%20model%20formats) を使用して、Photoshopの3D絵画ツールを使用することもできます。

* [Substaince Painterプロジェクト](Substance) - 高度なカスタムスキニングのための完全 [Substance Painter](https://www.allegorithmic.com/products/substance-painter) プロジェクト。 [example texture sets](Exported%20Texture%20Sets) のいずれかをダウンロードして変更することもできます。

![UVレイアウトの例](docs/UVLayout.jpg)

ベースロボットアバターのUVレイアウトは意図的に、X（水平）軸に沿って対称的になっています。 これにより、テクスチャの半分をペイントし、反対側にフリップすることができるため比較的簡単になります。 Photoshopなどの一部の画像編集アプリケーションには、リアルタイムで対照的に両側をペイントできるミラーリングツールが組み込まれています。

![パンダボットの例](docs/PandaBot.jpg)

ロボットアバターのスキンを変更する最も簡単なバージョンは、単純に「baseColor」マップをペイントすることです。 しかし、HubsはglTF規格を使用しているので、 [物理ベースの材料](https://www.allegorithmic.com/pbr-guide)に関連する多くのマップタイプをサポートしています。 現在、デフォルトのアバターは次のものを使用しています：
- Base Color (ベースカラー)
- Emissive (エミッシブ)
- Normal (ノーマル)
- Ambient Occlusion (アンビエントオクルージョン)
- Roughness (粗さ)（黒=光沢、白=粗い）
- Metallic (メタリック)（黒=非金属、白=完全金属）

**注:Ambient Occlusion, Roughness, Metallicは単一の画像で、それぞれ赤、緑、青の各チャネルを占めるテクスチャと組み合わせる必要があります。 ** これは** _'ORM'_ テクスチャと呼ばれることがあります。</p>

__テクスチャの解像度は 1024x1024 以下にすることを強くお勧めします。__ これの主な理由は、Hubsがウェブベースのアプリケーションであるため、大きなファイルはロード時間が長くなり、特にモバイル デバイスではパフォーマンスが低下することがあるからです。 _すべてのテクスチャは2の累乗でなければなりません（64、128、256、512など）。_













## 独自のカスタムアバターモデルを作成する

**重要: このリポジトリをクローンしている場合、 _まず [GitLFS](https://git-lfs.github.com/)_ をインストールしなければならない(絶対に)。**



ロボットアバターを変更したい場合は、我々は次のリソースを提供しています。

* [Blender Source Files](Blender/AvatarBot) で、我々のロボットアバターで入手できます。 **これらの.blendファイルの使用方法については、[Blender/AvatarBot](/Blender/AvatarBot) フォルダ内の readme を確認してください。**

* [Exported GLBs](Exported%20GLB%20models)/[Exported OBJ](Other%20model%20formats) は、任意のエディタに使用したい場合に利用できます。

ガイドとして使用するファイル例を提供しているので、カスタムモデルでは [Blender 2.8 beta](https://builder.blender.org/download/) を使用することをお勧めします。 （通常、スケルトンのセットアップはモデリングアプリケーションによって異なります。これにより、ボーンの回転の予期しない変更が原因でスケルトンのインポート/エクスポートが少し難しくなる可能性がありますが、Blender以外のものを使用することも可能です。） 注意: .blendファイルは組み込みのglTFエクスポーターのため、 [Blender 2.8ベータ](https://builder.blender.org/download/) で作成されました。 Blender用のglTFインポーター/エクスポーターは現在開発中です。 いつかバグが起こる事だと思いますので確認した場合は [報告してください](https://github.com/KhronosGroup/glTF-Blender-IO/issues)。

HubsアバターはVR用です。つまり、実際の単位で作業する必要があります。 一般的なアバターの高さは約1.7メートルです。 注：これは通常の「直立時の高さ」です。 表示されていない脚も、その全体的な高さの一部です。

![アバターの高さ図](docs/avatarHeight.jpg)

接尾辞 *_base* を持つファイルの殆どは、新しいアバターモデルを作る時に参照できるテンプレートの基本ロボットアバターのBarebonesを参照してます。 通常、Blenderのワークフローでは、 [AvatarBot_base_for_export.blend](/Blender/AvatarBot)のオブジェクトを「Link (リンク)」または「Append (アペンド)」して、既存のアーマチュア（骨格）とそれに付随するアニメーションを使用し、アタッチする独自のモデルの基礎として使用します。

アーマチュアは、[High Fidelity](https://docs.highfidelity.com/en/rc80/create/avatars/avatar-standards.html#skeleton)で提供されているスケルトンと同じ階層と命名規則に大きく基づいています。 また、骨の向きに関してはVRChatと同様の構造を持っています。 ただし、現在のHubsの仕様では、インバースキネマティクス（IK）を使用していないため、階層内の一部のボーン、つまり下半身と腕のジョイントを削除しています。 これは今後の更新で変更される可能性があります。
