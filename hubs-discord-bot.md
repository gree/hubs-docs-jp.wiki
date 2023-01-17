---
id: hubs-discord-bot
title: Discordボット
---
[Original Page](https://hubs.mozilla.com/docs/hubs-discord-bot.html)

訳注：`hubs!` コマンドや細かな設定については Discordのサービスポリシー変更のおかげで利用できなくなっていることが2022/9/7に開発者DOMさんよりアナウンスされています（[公式Discord](https://discord.com/channels/498741086295031808/537752059991031818/1016816679503794316)）。

> チャンネルのトピックにhubsのURLを入れることで、ルームバインディングのためにまだ動作するはずです。


## 概要
Hubs Discord Botを使用すると、HubsルームをDiscordチャットサーバーに簡単に接続することができます。HubsルームがDiscordチャンネルに関連付けられると、ユーザーにはDiscordの役割に基づいた能力がHubsルームに割り当てられます。たとえば、Discord のオーナーやモデレーターは、Hubs ルームの設定を変更したり、ルーム内のユーザーをモデレートしたりすることができるようになります。


![Hubs Discordボット](img/discord-bot.jpeg)

## 機能

* Hubsルームに参加するユーザーを認証することができます。
* Hubsルームで作成されたテキストチャットや写真の記録を保存します。
* Hubsルームに誰かが参加したときや退出したときに、Discordチャンネルに投稿します。

<!--<iframe width="560" height="315" src="https://www.youtube.com/embed/5HtRJolThZ8" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen mark="crwd-mark"></iframe>-->


[![https://www.youtube.com/watch?v=5HtRJolThZ8](https://img.youtube.com/vi/5HtRJolThZ8/0.jpg)](https://www.youtube.com/watch?v=5HtRJolThZ8)

## セットアップ
あなたのルームが hubs.mozilla.com でホストされている場合…

1. [こちらをクリック](https://discordapp.com/oauth2/authorize?client_id=509129921826914304&permissions=536890368&scope=bot)して、Hubs Discord ボットをあなたの Discord サーバーに招待してください。
2. Hubs を実行したいチャンネルを選択するか、新しいチャンネルを作成してください。
3. これらのチャンネルでボットに適切なパーミッションを与えます（下を参照）。
4. Hubs を実行させたいチャンネルに `Hubs` という名前の Webhook を作成します（チャンネルの設定→連携サービス）
このウェブフックを使用して、チャットの橋渡しとHubsのステータス更新を送信します。
5. ボットを試してみてください ボットが参加しているチャンネルに `!hubs` と入力して、できることをいくつか見てみましょう。

Hubs Cloudをお使いの場合、このボットは[こちらから開発状況を確認してください](https://hubs.mozilla.com/docs/hubs-cloud-discord-bot.html)。
（訳注：日本語版の[旧ドキュメント](https://github.com/gree/hubs-docs-jp/wiki/hubs-cloud-discord-bot)も存在します）


### Discordユーザーの権限：

あなたのルームのユーザーは、ボットがバインドされているチャンネルで Discord のロールが持っている権限を引き継ぎます。

- 部屋に入るには、"チャンネルを見る" パーミッションが必要です。
- モデレーターになるには、"Kick Members" 権限（および "View Channel" 権限）が必要です。
    - モデレーターは、Hubsルームにいるメンバーをキックしたりミュートしたりすることができます。
    - モデレーターは、オブジェクトの作成と操作、ドローイング、ビデオの共有が可能です（ルーム設定でこれらがオフになっている場合）。
    - 注意：モデレーターになれるのは、Eメールが認証されているDiscordユーザーだけです。
- ルームオーナーになるには、"チャンネル管理" (および "キックメンバー" と "チャンネルを見る") が必要です。
    - ルームオーナーは、ルームの名前とシーンの変更、その他のルーム設定の変更、ルームの閉鎖が可能です。
    - 注意: ルームオーナーになれるのは、認証されたメールアドレスを持つディスコードユーザーのみです。
- Discord権限はDiscordのロールを通してグローバルに設定するか、特定のチャンネルでそのユーザー/ロールに与えられるパーミッションのどちらかです。

### ボットの権限
このボットを動作させるには、お使いのDiscordサーバー上とチャンネル上で以下のパーミッションが必要です。

- メッセージの送信 `Send messages`, メッセージを読む `Read messages`, 埋め込みリンク `Embed links` は、チャンネルにリンクされた Hubs ルームと、チャンネル内で送信されるメッセージを Discord 上でブリッジするために必要です。
- ウェブフックの管理 `Manage webhooks` は、ボットがチャットの橋渡しをするためのウェブフックを見つけて使用するために必要です。
- チャンネルの管理 `Manage channels` は、ボットがチャンネルのトピックを設定し、チャットをブリッジするために必要です。
注意: サーバーにボットを追加する際、グローバルにこの権限を要求するのではなく、特定のグループやチャンネルでボットにこの権限を付与することをお勧めします。


![image](https://user-images.githubusercontent.com/5110708/212954407-49a1cc94-a0c4-45b3-bcf4-7b495be1132a.png)

### コマンド

以下の機能は、現在のボットコマンドの概要と、Discordサーバー内のユーザーがどのようにアクセスできるかを説明しています。
(訳注：🦆は不要です。 ``!hubs`` というコマンドになります)

🦆 `!hubs` - 現在リンクされているルームに関する情報を一覧表示します

🦆 `!hubs create` -  デフォルトの Hubs ルームが作成され、その URL がチャンネルトピックに置かれます。hubs create で作成されたルームは、この Discord チャンネルからモデレーションのパーミッションを継承し、このチャンネルにいる Discord ユーザのみがルームに参加することができるようになります。

🦆 `!hubs create \[environmental URL(環境URL)\] \[name(名前)\]` - 与えられた環境と名前で新しいルームを作成し、そのURLをチャンネルトピックに入れます。 有効な環境URLには、GLTF、GLB、およびSpokeシーンページが含まれます。

🦆 `!hubs help` - Hubsボットの使用方法に関する情報を入手する

🦆 `!hubs stats` - ルームの使用状況に関する統計情報をいくつか表示します。

🦆 `!hubs remove` - ルームURLをトピックから削除し、このDiscordチャンネルとハブの接続を停止します。

🦆 `!hubs notify set [datetime]` - 指定された未来の時間に一回限りのルーム参加通知を @here で送ります。

🦆 `!hubs notify clear` - 保留中のすべての通知を削除します。

